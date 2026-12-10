# S04: Schedule owner has current entitlement checked before generation

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** New User Story. **Parent:** F4. **Scope:** Pilot.

**Story:** As a client administrator, I want scheduled generation to use my current reporting entitlement so that a schedule cannot continue producing output after my access is withdrawn.

**Source:** PRD 4.4 F4.2; F2 non-functional requirements; CR-04.

**Acceptance criteria**
1. Given an owner currently entitled to the saved report and data scope, When a scheduled occurrence reaches generation, Then the entitlement check permits only that current client and division scope.
2. Given the owner is no longer eligible, When generation is attempted, Then no report output is generated.
3. Given an occurrence is denied because the owner is no longer eligible, When that denial is processed, Then future runs of the schedule are disabled.
4. Given generation is denied for lost entitlement, When the denial occurs, Then an audit record of the denial is available.

**Dependencies/open questions:** Existing entitlement rules, S02 and audit capability S07; test scheduled authorization Q5.

**Edges elsewhere:** Viewer download entitlement S06. Mid-generation entitlement changes are not specified; Security must resolve before promising behavior beyond the stated pre-generation check.

**INVEST flags:** I: scheduling/audit dependencies. E/S: Security and Engineering confirmation required.
