# S14: Reporting Engineering can measure scheduled failures without hiding missed runs

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** New User Story. **Parent:** F2. **Scope:** Pilot measurement.

**Story:** As a Reporting Engineering analyst, I want scheduled attempts distinguished from missed or disabled occurrences so that I can evaluate the pilot's failure rate without masking missing runs.

**Source:** PRD section 6 M3 and measurement qualification; section 9 instrumentation.

**Acceptance criteria**
1. Given scheduled execution records in the post window, When M3 is calculated, Then the result is failed actual attempts divided by actual attempts, counting each attempt once.
2. Given missed or disabled occurrences, When the measurement is reported, Then those occurrences are reported separately rather than counted as actual attempts.
3. Given no actual attempts in the window, When M3 is reported, Then it is marked unavailable instead of reported as zero failures.
4. Given incomplete execution coverage, When the result is reported, Then the result is qualified and identifies the missing coverage.

**Dependencies/open questions:** S02/S04/S05; actual-attempt telemetry and Q8 measurement validation. The <=5% target is an evaluation threshold, not a runtime guarantee.

**Edges elsewhere:** Demand/adoption and on-demand timing S15. No automatic retry requirement introduced.

**INVEST flags:** I: telemetry dependency. E/S: confirm data availability and sprint size.
