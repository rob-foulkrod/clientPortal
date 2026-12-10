# Self-service client reporting: product requirements

*Sample PRD for training, built on the ClientPortal demo project. People, clients, figures and dates are fictional; work item numbers, decision IDs (D-001 to D-009) and wiki pages refer to the ClientPortal project in Azure DevOps.*

| Field | Entry |
|---|---|
| Owner | Rob Foulkrod, Product Owner, Reporting and Insights |
| Status | In review |
| Version and date | 0.4 · 2026-12-09 |
| Request | Epic 5622, "Business request: flexible, self-service client reporting" (INTAKE-01), submitted 2026-12-01 by Client Service leadership and co-sponsored by Cora Thomas, Client Relationship Director |
| Sources | Epic 5622 and its comment; backlog findings for 5622 (docs/intake/5622-backlog-findings.md); ClientPortal wiki: Home (current reporting experience and 2026 Q3 evidence), Decision log (D-001 to D-009), Product history, Teams and personas; discovery interviews 1 to 6 (December 2026) |
| Approvers | Hannah Haynes, Product Manager, Client Portal; business sponsor, Client Service leadership [OPEN QUESTION: named sponsor]; Christian Forsberg, Information Security Partner; Rajesh Santoshi, Engineering Lead, Reporting and Insights |

## 1. Objective

Provide clients with a more flexible, self-service reporting experience while reducing the internal effort required to fulfill ad hoc reporting requests.

## 2. Problem

In the requester's words (Epic 5622): "Our client reporting experience is lackluster. Clients must navigate through the application, locate a report, select a reporting period, submit the request, and then wait several minutes or longer for the report to generate. Clients are limited to approximately five standard reports. When clients need different fields or a report outside those options, internal teams often have to fulfill the request manually."

Evidence:

- Clients still have the five standard reports migrated like-for-like in 2025: Membership Summary, Member Changes, Contributions & Billing Reconciliation, Benefit Payments and Service Request Activity. · Wiki Home 2.4; Epics 5108 and 5170; D-001
- Client Reporting Operations (six analysts) fulfills about 290 manual ad hoc report requests a month, averaging 2.6 hours each: about 754 hours a month, or about 9,000 hours a year, against a five-business-day target. · Epic 5502; wiki Home 2.4
- 61% of ad hoc requests are a standard report plus extra fields, and 22% repeat the same request every month. · Epic 5502
- The most requested fields missing from the standard reports are employee ID, hire date, work location, cost center (outside Contributions & Billing Reconciliation), GL code, coverage tier, dependent count and termination reason. Salary band is requested but classified as restricted. · Wiki Home 2.4; 5526
- 18% of standard report requests are abandoned before they finish, and about a third of those are resubmitted within an hour. · 5517; wiki Home 2.4
- Generation time is about 4 minutes at P50 and 18 minutes at P95. At month-end the P95 for the largest clients is about 41 minutes, and Contributions & Billing Reconciliation times out for clients with 40,000 or more members. · 5296; bug 5604 (BUG-01)
- Reporting satisfaction is 3.1 of 5, against 3.9 for the portal overall. · 5519
- 9 of the 25 largest clients raised reporting in renewal conversations. · Epic 5502
- Three earlier attempts shaped what is possible now. The scheduled email pilot was stopped (5239, D-002), client-chosen columns were deferred until a governed field catalog existed (5309, D-003), and report-ready notifications were deferred until reports ran on asynchronous workers (5445, D-007). The approved-field catalog (5378) and the asynchronous workers (5449) now exist. · Decision log; backlog findings for 5622

## 3. Users

| User or role | Need | How many | Source |
|---|---|---|---|
| Client admin (HR or benefits administrator) | Run membership and member-change reports with the fields they need, without waiting on the page or raising ad hoc requests | Most of the about 7,500 active client users a month [OPEN QUESTION: split by role] | Wiki Home 2.1 and 2.2; interview 2 (Olivia Wilson, Contoso, Ltd.) |
| Client finance user | Reconcile contributions and payments to the general ledger in one pass, with GL code and cost center on every finance report | [OPEN QUESTION] | Interview 3 (Riley Johnson, Fabrikam, Inc.); 5368 (R-04) |
| Client executive or viewer | Receive the same recurring summaries without asking anyone | [OPEN QUESTION] | Interview 4 (Teresa Andrade, Woodgrove Bank); 5220 (R-02) |
| Reporting ops analyst, Client Reporting Operations | Less repeat manual work, and time for complex analysis | Six analysts | Wiki Home 2.4; interview 1 (Joni Shah) |
| Support analyst, Client Service | Tell on first contact whether a request is queued, timed out or failed | [OPEN QUESTION] | Interview 5 (Gurpreet Bawa) |
| Client manager or relationship director | Remove reporting as a renewal objection | [OPEN QUESTION] | Interview 6 (Cora Thomas); Epic 5502 |

## 4. In scope (feature level)

The Release column shows R1, the first release, or R2, which follows. Readiness material in Phase 7 describes R1 only.

### F1. Customizable client reporting

Clients start from a standard report and choose which approved fields appear, in what order, for a period they choose. This replaces the most common ad hoc request: a standard report with different fields.

| ID | Requirement | Release | Source |
|---|---|---|---|
| F1.1 | Clients can start from any of the five standard reports and add or remove fields from the approved-field catalog. | R1 | 5183 (R-01), 5603 (R-12), 5368 (R-04); 5526; catalog 5378 meets the D-003 condition |
| F1.2 | Clients can reorder and sort the fields in a customized report. | R1 | Removed story 5325 (D-003); interview 2 |
| F1.3 | Customized reports use the existing period presets and custom ranges of up to 12 months. | R1 | 5308, 5355 |
| F1.4 | Fields the catalog classifies as restricted, such as salary band, are never offered. | R1 | D-005; wiki Home 2.4 |
| F1.5 | Clients can build a report from a blank layout using catalog fields. | R2 | 5307 (R-03); revisits D-006 in 2027 planning |

### F2. Saved and scheduled reporting

Clients save a report configuration and have it run on a schedule, with the output delivered inside the portal. This replaces the monthly ad hoc repeats and the stopped email pilot.

| ID | Requirement | Release | Source |
|---|---|---|---|
| F2.1 | Clients can save and name a report configuration: report, fields, filters, period and format. | R1 | 5475 (R-07); removed story 5326 |
| F2.2 | Clients can schedule a saved report to run weekly, monthly or quarterly. | R1 | 5220 (R-02); interview 4; removed pilot stories 5261, 5262 |
| F2.3 | Scheduled output is delivered inside the portal, in Recent reports, to the schedule owner and the recipients they choose. No report file is sent by email. | R1 | D-002; 5239 |
| F2.4 | Clients can view, edit, pause and cancel their schedules. | R1 | Removed pilot stories 5265, 5266 |
| F2.5 | Clients are told when a scheduled run fails, with the reason. | R1 | Use case; 5290 |
| F2.6 | Client Reporting Operations can see every active schedule for a client. | R2 | Removed pilot story 5267; interview 1 |

### F3. Asynchronous report generation, delivery and status

Clients submit a report and carry on working. They can see where it is and are told when it's ready.

| ID | Requirement | Release | Source |
|---|---|---|---|
| F3.1 | A submitted report appears in Recent reports straight away, and the user can leave the page without losing it. | R1 | Bug 5584 (BUG-02); builds on 5619, in progress |
| F3.2 | Clients can see whether each report is queued, processing, completed or failed. | R1 | 5482 records these states internally; clients can't see them today |
| F3.3 | Clients are notified in the portal and by email, as a link and never the file, when a report is ready or has failed, following their notification preferences. | R1 | 5404 (R-05); D-007 condition met by 5449; notification service 5430; 5469 |
| F3.4 | Clients can cancel a queued request, which frees a place under the per-client cap. | R1 | D-009; interview 2 |

### F4. Secure access to reporting data and standard reports

Clients only see data and choose recipients they're authorized for, the five standard reports keep working, and every self-service action is traceable.

| ID | Requirement | Release | Source |
|---|---|---|---|
| F4.1 | Customized, saved and scheduled reports apply the same row-level security and division data scopes as the standard reports. | R1 | 5379, 5415, 5337; bug 5413 |
| F4.2 | Clients can choose only recipients who are portal users authorized for the report's data scope. | R1 | D-002 |
| F4.3 | The five standard reports remain available and unchanged for clients who don't customize them. | R1 | Business sponsor; D-001 |
| F4.4 | Support analysts can see whether a request is queued, processing, timed out, failed or cancelled, with an actionable reason, without seeing restricted client data. | R1 | 5290; interview 5; related 5634, in progress |
| F4.5 | Every customized run, schedule change and in-portal delivery is recorded in the audit log. | R1 | D-002; Information Security review, 2026-12-07 |

## 5. Out of scope

| Item | Reason | Revisit when |
|---|---|---|
| Dashboards or a business-intelligence platform (5567, R-11) | A different product; not what most requests ask for | Not planned |
| Raw data extracts or a reporting API (5428, R-06) | D-005 requires a separate decision | Separate decision request |
| Emailing report files, or sending reports to people without portal access (5509, R-09; part of 5220, R-02) | D-002 | Only with a new Information Security decision |
| Keeping generated files longer than 30 days, or a bulk archive of past reports (5609, R-13) | D-004 | Not planned |
| Year-over-year comparison in Membership Summary (5492, R-08) | A standard report change, not self-service | Next round of standard report enhancements |
| Report-like outputs in other modules, such as the enrollment tile and billing exports | Owned by other teams | Not planned |
| Replacing internal operational reporting | Unrelated to the client experience | Not planned |

## 6. Assumptions

| Assumption | How we'll check it | Owner (role) |
|---|---|---|
| Most of the 61% of ad hoc requests that are "a standard report plus fields" can be met from the approved-field catalog. | Re-code 100 recent ad hoc requests against the catalog | Product owner, with the Data Platform Lead |
| Clients with recurring needs will schedule reports instead of asking (22% repeat every month). | Usability test with five client admins | UX Lead |
| Executives who rarely sign in will accept in-portal delivery. | Interview three client executives | Product owner |
| The catalog's sensitivity classification can be enforced per user role (field-level security, the condition in D-003). | Architecture review | Data Platform Lead; Engineering Lead, Reporting and Insights |

## 7. Dependencies

| Dependency | Needed for | Owner (role) | Status |
|---|---|---|---|
| Report request resilience: 5619 (report keeps running after the user leaves the page) and 5634 (support sees timed out, failed or cancelled) | F3.1, F4.4 | Engineering Lead, Reporting and Insights | In progress (Epic 5560) |
| Contributions report optimization: 5618 (Contributions & Billing Reconciliation within 15 minutes for 40,000+ members) | F2, F3 | Engineering Lead, Reporting and Insights | In progress (Epic 5560) |
| Report-ready and failure templates in the notification service (D-007) | F2.5, F3.3 | Product Owner, Platform | Not started |
| Field-level security on the approved-field catalog (D-003, D-005) | F1.1, F1.4, F4.1 | Data Platform Lead | [OPEN QUESTION] |
| Audit log accepts report and schedule events | F4.5 | Product Owner, Platform | Not started |
| Review of the per-client cap (D-009) | F2.2, F3.4 | Engineering Lead, Reporting and Insights | Due Q1 2027 |

## 8. Constraints

| Constraint | Applies to | Source |
|---|---|---|
| Report files containing personal data are never sent by email. Recipients must be authenticated portal users authorized for the data, and delivery happens inside the portal with audit logging. | F2, F3.3 | D-002 |
| Clients see curated, approved fields only, with row-level security. No direct database access or unrestricted extracts. | F1, F4 | D-005 |
| Each client is limited to three concurrent report requests during peaks. The cap is temporary and under review in Q1 2027. | F2, F3 | D-009; 5587 |
| Reporting data refreshes every four hours, and each report shows its data-as-of time. | All | 5380; 5424 |
| Contributions & Billing Reconciliation for clients with 40,000 or more members must complete within 15 minutes. | F2, F3 | 5618 |
| Period boundaries follow the client's time zone. | F1, F2 | Bug 5549 (BUG-03) |
| WCAG 2.2 AA, including tagged PDF output. | All | Wiki Home 2.6 |

## 9. Success measures

| Measure | Baseline | Target | Source of data | Measured when |
|---|---|---|---|---|
| Manual ad hoc report requests a month | About 290 (2026 Q3) | 174 (40% fewer) | Ad hoc request analytics (5515) | 90 days after R1 |
| Ad hoc requests that repeat every month | 22%, about 64 a month (2026 Q3) | 15 a month | Ad hoc request analytics (5532) | 90 days after R1 |
| Internal effort on ad hoc reports | About 754 hours a month (290 × 2.6 hours) | [OPEN QUESTION] | Effort and turnaround tracking (5318) | 90 days after R1 |
| Active clients with at least one saved or scheduled report | 0 (new capability) | 40% of about 160 clients (64) | Report usage telemetry (5253) | 60 and 90 days after R1 |
| Standard report requests abandoned before completion | 18% (2026 Q3) | 8% | Report usage and abandonment analytics (5517) | 30 days after R1 |
| Month-end P95 generation time, largest clients | About 41 minutes | 15 minutes or less | Generation time percentiles (5296) | First two month-ends after R1 |
| Reporting satisfaction | 3.1 of 5; portal 3.9 (2026 Q3) | 3.6 | Reporting pulse survey (5519) | 90 days after R1 |
| Reporting-related support contacts | [BASELINE NEEDED] | [OPEN QUESTION] | Service desk | 90 days after R1 |
| Largest clients raising reporting at renewal | 9 of 25 (2026) | [OPEN QUESTION] | Client relationship records | Next renewal cycle |

## 10. Open questions

| Question | Blocks | Owner (role) | Needed by |
|---|---|---|---|
| Is this initiative the "dedicated reporting redesign" that D-008 is waiting for? If so, reports should be findable from global search (5544, R-10). | Scope | Product Manager, Client Portal | Sign-off |
| Can the approved-field catalog enforce field-level security by role, as D-003 requires? | F1.1, F1.4, F4.1 | Data Platform Lead | Before story writing |
| Will a viewer portal account work for executives who receive scheduled reports (5220, R-02; interview 4), or is another route needed within D-002? | F2.3, F4.2 | Information Security Partner | Sign-off |
| What is the target for internal hours saved? | Success measures | Business sponsor | Sign-off |
| Should the blank-layout builder (F1.5) move into R1 now that 2027 planning has started (D-006)? | F1.5 | Product Manager, Client Portal | Sign-off |

## 11. Gaps and inconsistencies

- Epic 5622 asks for reports "outside those options", but R1 covers customizing the five standard reports only; the blank-layout builder is R2 (D-006). · Sections 2, 4
- 5220 (R-02) asks for monthly delivery to HR leadership who may not be portal users, which D-002 doesn't allow. · Sections 4, 5, 10
- The month-end targets depend on Epic 5560 work that is still in progress (5618, 5619). · Sections 7, 9
- A first-cut backlog under Epic 5622 was created from version 0.2 and hasn't been checked against the changes in versions 0.3 and 0.4. · Section 12

## 12. Change log

| Version | Date | Change | Reason | Agreed by (role) |
|---|---|---|---|---|
| 0.1 | 2026-12-02 | First draft from Epic 5622, the backlog findings and the wiki evidence | — | — |
| 0.2 | 2026-12-04 | Added the discovery findings from six interviews; shared with the Business Analyst, who started a first-cut backlog under Epic 5622 | Discovery complete | Product owner |
| 0.3 | 2026-12-07 | Removed emailing report files and recipients without portal access; added F4.5 audit logging | Information Security review (D-002) | Information Security Partner |
| 0.4 | 2026-12-09 | Schedule frequencies changed from daily, weekly and monthly to weekly, monthly and quarterly; blank-layout builder (F1.5) moved to R2 | Month-end capacity (D-009); D-006 | Product Manager, Client Portal; Engineering Lead, Reporting and Insights |
