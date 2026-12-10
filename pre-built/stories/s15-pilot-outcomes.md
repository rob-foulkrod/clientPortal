# S15: Product owner can evaluate pilot demand, adoption and on-demand timing

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** New User Story. **Parent:** F2. **Scope:** Pilot measurement.

**Story:** As a Product Owner, I want cohort-based demand, adoption and on-demand timing results so that I can decide whether to iterate, expand, adjust scope or stop the pilot.

**Source:** PRD section 6 M1/M2/M4 and measurement qualifications; CR-06; section 9.

**Acceptance criteria**
1. Given the agreed cohort and complete post-window months, When M1 is reported, Then it shows the mean monthly distinct manual Membership Summary requests including Client Service referrals against the 43/month baseline and <=35/month target.
2. Given an enrolled roster and final-month usage, When M2 is reported, Then it shows unique enrolled organizations with a saved or scheduled run divided by enrolled organizations against the >=60% target.
3. Given timed successful on-demand runs, When M4 is reported, Then it shows the proportion ready within 10 minutes from portal acceptance against baseline 26/36 and target >=80%, with failed, timed-out and untimed runs reported separately.
4. Given a zero denominator or incomplete coverage for a measure, When the result is reported, Then it is unavailable or qualified with the missingness shown.
5. Given the roster or calendar differs from the planned comparison, When results are prepared, Then a comparable window is agreed before a pilot comparison is presented.

**Business rules:** Planned comparison is September-November 2026 versus January-March 2027 for the same cohort, excluding December; these are evaluation windows, not launch commitments. Report channel routing, seasonality and concurrent reliability changes; do not claim causation.

**Dependencies/open questions:** Operations fulfillment logs, enrollment roster, Product Analytics run telemetry, O-02 matched timing evidence and Q8 coverage validation. Preserve the baseline-source references; no new extraction scope assumed.

**Edges elsewhere:** M3 S14; later Member Changes M5 remains Q2 and is not assessed in this pilot.

**INVEST flags:** I: multiple evidence sources. E/S: potentially too large for one sprint; split by measure if Engineering cannot confirm size. T: confirm available source fields before sprint entry.
