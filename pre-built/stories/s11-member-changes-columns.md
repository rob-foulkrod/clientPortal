# S11: Client administrator can choose approved Member Changes columns

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** Proposed update to #5603; compare #5183 first. **Parent:** F1. **Scope:** Later initiative, not pilot.

**Story:** As a client administrator, I want to choose Member Changes columns from the approved report-specific list so that I can tailor reconciliation output without requesting an unrestricted extract.

**Source:** PRD 4.1 F1.1/F1.2; CR-01; #5603/#5183.

**Business rules:** Do not implement before the allowlist is confirmed. Requested hire date, employee ID, work location or termination reason are not automatically approved.

**Acceptance criteria**
1. Given a confirmed Member Changes allowlist, When an authorized administrator selects columns, Then the offered choices are limited to that report's approved list.
2. Given selected approved columns and existing report filters, When the report is generated, Then its selectable output columns match the permitted selections.
3. Given an attempt to request an unapproved field, When the report request is processed, Then that field is not included in output.
4. Given client and division restrictions, When tailored output is generated, Then it contains no rows outside the user's permitted scope.

**Dependencies/open questions:** Existing catalog #5378; Q2 allowlist and later M5 baseline/target; Q1 duplicate handling with #5183.

**Edges elsewhere:** Existing formats S10; retrieval S06. No arbitrary fields, new datasets or builder.

**INVEST flags:** E/T: allowlist blocks implementation/test fixtures. I: catalog dependency. S: confirm after allowlist.
