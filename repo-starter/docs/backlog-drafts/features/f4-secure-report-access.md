# Feature Draft: Secure access to reporting data and existing standard reports

| Field | Entry |
|---|---|
| Work item type | Feature |
| Proposed parent | [Epic 5622: Business request: flexible, self-service client reporting](https://dev.azure.com/classroomDemos/ClientPortal/_workitems/edit/5622) |
| Status | Draft for PO review; not approved to write |
| Source | [Client Reporting PRD, F4 / section 4.4](../../prd/client-reporting.md#44-f4--secure-access-to-reporting-data-and-existing-standard-reports) |
| R1 boundary | Preserve existing standard reports and apply generation, retrieval, audit and expiry controls to scheduled pilot output |

## Description

As a client administrator and report viewer, I want existing reporting capabilities preserved and current entitlements enforced for scheduled output so that the pilot does not weaken access to client or member data.

## Scope

- Preserve authorized access to existing standard reports and their catalog-approved formats.
- Check the schedule owner's current entitlement and client/data scope before generation; if no longer eligible, do not generate output, disable future runs and audit the denial.
- Check the viewer's current entitlement and client/data scope at retrieval; deny and audit unauthorized access.
- Audit generation, access and denial; show each output's expiry date and delete generated files 30 days after creation.
- Deliver scheduled output only through the portal to authorized portal users.

## Exclusions

- Support analyst status visibility without member rows or files (F4.3); role mapping and authorization remain an open follow-up.
- Unrestricted/raw extracts, arbitrary fields, a new external reporting API, email attachments or unauthorized/non-portal sharing.
- New Excel export or other format not already approved in the catalog.
- Applying the 30-day generated-file retention period to audit events or request status.

## Proposed child stories

- [05 - Continue using existing standard reports and approved formats](../stories/05-preserve-standard-reports.md)
- [06 - Recheck schedule owner entitlement before generation](../stories/06-check-owner-entitlement-before-generation.md)
- [07 - Recheck viewer entitlement on every report download](../stories/07-check-viewer-entitlement-on-download.md)
- [08 - Show output expiry and remove files after 30 days](../stories/08-show-expiry-and-delete-report-files.md)

## Dependencies and decisions

- Verify existing report catalog, entitlements, audit, download and file-deletion mechanisms with Data Governance, Security and Engineering.
- Confirm the report/format matrix and test identities; historical XLSX work does not approve new export scope.
- Resolve partial division entitlement loss, entitlement/audit service failures, viewer role mapping, audit evidence, expiry boundary/time zone and deletion-failure remediation.
- Confirm the Support status-view role mapping separately before any F4.3 work.

## Measures

No feature-specific success metric is defined by the PRD. R1 launch readiness requires evidence for current entitlement enforcement, auditing, portal-only retrieval and 30-day output expiry/deletion. Do not invent a security or service-level target.

## Feature split rationale

No split proposed. F4.1, F4.2 and F4.4 are the access-preservation and control boundary for reporting and pilot output. Separate stories isolate regression coverage, generation authorization, retrieval authorization and retention. F4.3 is excluded from R1 rather than split into another feature.

## Readiness

Feature is a proposal, not sprint-ready scope. Resolve blocking security and retention questions, verify existing control reuse, decide whether preserving standard reports is a separate story or regression obligation, and size the child work. This draft does not create or modify any work item.

## Tag

`ai-drafted`
