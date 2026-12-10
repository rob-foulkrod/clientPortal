# S07: Reporting control reviewer can audit generation and file access

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** New User Story. **Parent:** F4. **Scope:** Pilot.

**Story:** As a reporting control reviewer, I want report generation and access events recorded so that reporting activity and denials can be reviewed.

**Source:** PRD 4.4 F4.4; section 7 D-002/D-005.

**Acceptance criteria**
1. Given a scheduled report is generated, When generation occurs, Then a generation audit record is available.
2. Given an entitled user accesses report output, When access occurs, Then an access audit record is available.
3. Given an unauthorized generation or retrieval attempt, When it is denied, Then a denial audit record is available.

**Dependencies/open questions:** Existing audit capability; Q7 exact audit fields, authorized reviewer mapping and test access require Security confirmation. This story does not add a new audit UI.

**Edges elsewhere:** Specific denial outcomes S04/S06/S13. Audit retention and audit-system failure policy are unspecified; do not invent them.

**INVEST flags:** I: existing audit capability. E/T: Q7 blocks complete test fixtures. S: team confirmation required.
