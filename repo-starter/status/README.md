# status/

Delivery status files, one per report: status/<initiative>-<yyyy-mm-dd>.md, for example status/client-reporting-2026-12-14.md.

- Template: docs/templates/status-update-template.md (Part A is the backlog facts)
- Written by: the delivery-status agent and Phase 6 prompt 1
- Used by: the Cowork pipeline-update skill (Phase 6 prompt 4), which builds Part B. Cowork reads OneDrive and SharePoint, not this repository, so copy the file (or an Azure DevOps query export) to the SharePoint folder the scheduled prompt reads.
