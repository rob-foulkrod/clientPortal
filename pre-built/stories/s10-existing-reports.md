# S10: Entitled user can continue using existing standard reports and formats

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** New User Story or release regression checks; PO decision required. **Parent:** F4. **Scope:** Pilot guardrail.

**Story:** As an entitled report user, I want existing standard reports and approved formats preserved so that introducing saved and scheduled reporting does not remove my current reporting options.

**Source:** PRD 4.4 F4.1; sections 5 and 7; Reports Center catalog.

**Acceptance criteria**
1. Given an entitled user and a report in the existing catalog, When the user requests that standard report, Then it remains available under its existing entitlement rules.
2. Given a catalog report with existing approved output formats, When an entitled user selects its format, Then those approved formats remain available.
3. Given a user without entitlement to a standard report, When they attempt to access it, Then the introduction of scheduling does not grant access.

**Dependencies/open questions:** Existing Reports Center catalog and supported-format inventory; Q1 whether to publish a story or use release checks. No new Excel export.

**Edges elsewhere:** Download reauthorization S06; field selection S11.

**INVEST flags:** E/T: confirm catalog test inventory. S: may need test-selection refinement; do not assume one-sprint size.
