# S09: Reporting Operations can verify pilot runs respect the client cap

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** New validation User Story, or reuse #5578 after comparison. **Parent:** F2. **Scope:** Pilot readiness.

**Story:** As a Reporting Operations analyst, I want pilot scheduled requests validated against the existing peak cap so that month-end scheduling does not bypass shared-capacity protection.

**Source:** PRD 4.2 non-functional requirements; sections 7, 9 and 10; D-009.

**Acceptance criteria**
1. Given peak reporting conditions for one client, When scheduled and on-demand requests are exercised together, Then no more than three report requests for that client execute concurrently.
2. Given three client requests are executing, When another scheduled request for that client becomes due, Then that request does not increase executing requests beyond three.
3. Given the cap is exercised with pilot scheduling, When readiness results are reviewed, Then the evidence identifies whether the three-request limit was met.

**Dependencies/open questions:** Reuse closed #5575; existing workers and S02; confirm pilot workload and placement versus #5578 (Q1/Q5). This is validation, not a second capacity-control implementation.

**Edges elsewhere:** Delayed/failed status S05; missed occurrences counted separately S14. No latency guarantee or invented queue/retry policy.

**INVEST flags:** I: deployed cap and scheduling. E: workload and overlap decision outstanding. S: team confirmation required.
