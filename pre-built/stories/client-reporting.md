# Client Reporting: local User Story index

Source: [PRD v1.0](../../prd/client-reporting.md). Selection and update previews: [publish checklist](../client-reporting.md).

All S/F references are local labels, not Azure DevOps IDs. Proposed project: ClientPortal; area: `ClientPortal\Reporting and Insights`; epic: existing #5622. Each story has tag `ai-drafted`. Story points, priority, iteration and assignee are unspecified.

Common business rules: reuse existing generation, catalog and entitlement capabilities. Portal-only retrieval; no new notification, export format, latency guarantee or launch commitment. Pilot enrollment is not approved by selecting a story.

INVEST notation: N/V describe user needs and value; I flags dependencies; E/S require team estimation and one-sprint confirmation; T flags missing test inputs. No story is certified sprint-ready before those checks. Open questions Q1-Q8 are in the checklist.

## Individual story files

| Story | File |
|---|---|
| S01 | [Save and reuse Membership Summary settings](s01-saved-settings.md) |
| S02 | [Schedule a monthly Membership Summary](s02-monthly-schedule.md) |
| S03 | [Stop future scheduled runs](s03-stop-schedule.md) |
| S04 | [Check generation entitlement](s04-generation-entitlement.md) |
| S05 | [Return to scheduled report status](s05-scheduled-status.md) |
| S06 | [Retrieve authorized output](s06-authorized-retrieval.md) |
| S07 | [Audit generation and file access](s07-reporting-audit.md) |
| S08 | [Show expiry and delete expired files](s08-output-expiry.md) |
| S09 | [Verify pilot capacity controls](s09-pilot-capacity.md) |
| S10 | [Preserve existing standard reports](s10-existing-reports.md) |
| S11 | [Choose approved Member Changes columns](s11-member-changes-columns.md) |
| S12 | [Return to on-demand status (comparison only)](s12-on-demand-status.md) |
| S13 | [Diagnose assigned-client status in Support](s13-support-status.md) |
| S14 | [Measure scheduled failures](s14-scheduled-failure-measurement.md) |
| S15 | [Evaluate pilot outcomes](s15-pilot-outcomes.md) |
