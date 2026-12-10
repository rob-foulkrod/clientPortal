# S01: Client administrator can save and reuse Membership Summary settings

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** Proposed update to #5475. **Parent:** F2. **Scope:** Pilot.

**Story:** As a client administrator, I want to save a named Membership Summary configuration so that I can reuse division and format selections without entering them again.

**Source:** PRD 4.2 F2.1; #5475; I-01/I-02.

**Business rules:** Begin with existing division and format choices. Do not infer persistence of a fixed reporting period from the original request.

**Acceptance criteria**
1. Given an authorized administrator has selected a permitted division and existing format, When they save a named configuration, Then that configuration is available for reuse.
2. Given a saved configuration, When its authorized administrator reopens it after leaving the reporting task, Then its saved division and format selections are restored.
3. Given two saved configurations with different permitted selections, When the administrator opens either configuration, Then the restored selections match that configuration.
4. Given a user without reporting access to the client's configuration, When they attempt to reopen it, Then its saved settings are not disclosed.

**Dependencies/open questions:** Existing catalog and entitlements; Q6 name validation and configuration visibility rules need confirmation. Cross-user sharing is not specified.

**Edges elsewhere:** Monthly reporting period S02; changed generation entitlement S04. Do not assume broader saved-report editing/sharing.

**INVEST flags:** I: entitlement dependency. E/T: Q6. S: team confirmation required.
