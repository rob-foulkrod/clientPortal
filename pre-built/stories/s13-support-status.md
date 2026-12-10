# S13: Support analyst can diagnose assigned-client report status without files

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** New User Story. **Parent:** F4. **Scope:** Later initiative, not pilot commitment.

**Story:** As a Support analyst, I want status and error category for assigned clients without member rows or files so that I can diagnose requests without opening report contents.

**Source:** PRD 4.4 F4.3; I-04; W-01; CR-04/CR-05.

**Acceptance criteria**
1. Given a confirmed Support role and assigned client, When the analyst views a run, Then its status and recorded error category are visible.
2. Given an analyst uses the Support status view, When they inspect a run, Then member rows and report files are not exposed through that view.
3. Given an analyst is not authorized for a client, When they request that client's run details, Then access is denied.
4. Given unauthorized Support access is denied, When the denial occurs, Then an audit record of the denial is available.

**Dependencies/open questions:** Q3 Support mapping/assignments; Q7 error taxonomy and audit fixtures; existing statuses and audit capability.

**Edges elsewhere:** Client download authorization S06. No new access to report files granted by this story.

**INVEST flags:** E/T: role mapping and error categories unresolved. I: audit/status dependencies. S: team confirmation required.
