# S05: Eligible user can return to scheduled report status

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** New User Story, subject to #5577 boundary comparison. **Parent:** F3. **Scope:** Pilot.

**Story:** As an eligible report user, I want to see the status of scheduled runs after navigating away so that I can tell whether output is pending, ready or failed.

**Source:** PRD 4.3 F3.2 and non-functional requirements; CR-05.

**Acceptance criteria**
1. Given a scheduled run is pending, When an eligible user opens its status, Then it is identified as pending.
2. Given a scheduled run has ready output, When an eligible user opens its status, Then it is identified as ready.
3. Given a scheduled run failed, When an eligible user opens its status, Then it is identified as failed rather than pending or ready.
4. Given a run was visible before the user navigated away, When the user returns with the same entitlement, Then the run and its current status remain available.

**Dependencies/open questions:** Existing workers #5449, S02; Q4 comparison with reliability work. Visibility must use existing access rules.

**Edges elsewhere:** Actual retrieval S06; generation denial S04. Expired-file status wording is not specified; expiry display is S08. No notifications.

**INVEST flags:** I: workers/scheduling. E: overlap Q4 unresolved. S: team confirmation required.
