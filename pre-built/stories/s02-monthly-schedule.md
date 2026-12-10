# S02: Client administrator can schedule a monthly Membership Summary

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** Proposed update to #5220. **Parent:** F2. **Scope:** Pilot.

**Story:** As a client administrator, I want a saved Membership Summary to run monthly so that I do not have to submit the same recurring request manually.

**Source:** PRD 4.2 F2.2; 4.3 F3.2; CR-02; #5220.

**Business rules:** Run at 09:00 on the last calendar day in the client's confirmed time zone, including weekends, for the previous full calendar month. Output is retrieved in the portal, not sent to a list of leaders.

**Acceptance criteria**
1. Given an eligible saved configuration and a confirmed client time zone, When its monthly occurrence becomes due, Then a run is requested at 09:00 on the last calendar day in that time zone.
2. Given a monthly occurrence in January, When its reporting period is resolved, Then the period is the full December of the preceding year.
3. Given the last day of the month is a weekend or February has 29 days, When the occurrence becomes due, Then the scheduled date remains that month's last calendar day.
4. Given the client's time zone has not been confirmed, When an administrator attempts to enable the schedule, Then the schedule is not enabled.
5. Given an eligible monthly occurrence, When its run is requested, Then it uses the saved division and format selections.

**Dependencies/open questions:** S01, S04, existing workers and cap, confirmed time zone and pilot eligibility Q5. Scheduled submission timing is not a completion-time guarantee.

**Edges elsewhere:** Stop/replacement S03; failed runs S05; retention S08. Retry/missed-occurrence policy is not specified; do not invent automatic retries.

**INVEST flags:** I: S01/S04 dependencies. E/S: Engineering confirmation required; calendar cases must remain in scope.
