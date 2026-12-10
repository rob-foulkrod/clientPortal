# S08: Report viewer can see output expiry and cannot retrieve expired files

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** New User Story. **Parent:** F4. **Scope:** Pilot.

**Story:** As a report viewer, I want an output's expiry date shown and expired generated files deleted so that I know when retrieval ends and files are not retained beyond the approved period.

**Source:** PRD 4.4 F4.4; section 7 D-004; CR-04.

**Acceptance criteria**
1. Given generated output was created at a known time, When its expiry is shown to an eligible user, Then the displayed expiry date corresponds to 30 days after creation.
2. Given a generated file reaches 30 days after creation, When its retention period ends, Then that generated file is deleted.
3. Given a deleted expired file, When a previously entitled viewer attempts retrieval, Then the file cannot be downloaded.
4. Given an unexpired file and a stopped schedule, When expiry is evaluated, Then the file retains its original creation-based expiry rather than expiring because the schedule stopped.

**Dependencies/open questions:** Existing file lifecycle controls, S06; expiry verification Q5. Engineering must confirm the deletion mechanism meets the 30-day requirement without inventing a grace period.

**Edges elsewhere:** Audit of access/denial S07; historical metadata retention is not specified.

**INVEST flags:** I: lifecycle/download dependency. E/S: confirm retention testability and sprint size.
