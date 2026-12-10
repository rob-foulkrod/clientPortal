# S06: Authorized viewer can retrieve ready output in the portal

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** New User Story. **Parent:** F4. **Scope:** Pilot.

**Story:** As an authorized report viewer, I want download authorization checked against my current client and data scope so that I can retrieve permitted output without exposing another client's data.

**Source:** PRD 4.3 F3.2; 4.4 F4.2; section 5 X3; CR-04.

**Acceptance criteria**
1. Given ready, unexpired output within the viewer's current entitlement, When the viewer requests its portal download, Then retrieval is permitted.
2. Given a viewer's entitlement was withdrawn after generation, When they request the output, Then retrieval is denied and the file is not disclosed.
3. Given output contains data outside the viewer's current client or division scope, When they request retrieval, Then that unauthorized retrieval is denied.
4. Given an unauthorized retrieval attempt, When access is denied, Then an audit record of the denial is available.

**Dependencies/open questions:** Existing data-scope rules, S05, S07/S08. Download entitlement is independent of permission at generation.

**Edges elsewhere:** Expiry S08; output field allowlist S11. No email files, public links or non-portal recipients.

**INVEST flags:** I: status/audit/lifecycle dependencies. E/S: confirm scope fixtures and sprint size.
