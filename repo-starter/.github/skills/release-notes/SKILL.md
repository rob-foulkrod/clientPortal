---
name: release-notes
description: Drafts release notes from closed Azure DevOps work items and merged pull requests, with a section for clients, a section for internal teams and a "Not in this release" list. Use when asked what shipped, or to prepare release notes for a product release.
---
# Release notes
Inputs: the epic or feature ID and the date to report from.

1. List the work items closed under the epic since the date, and the merged pull requests linked to them.
2. Include an item only if it is closed and its linked pull requests are merged. Put everything else
   that was in scope (open, resolved but not merged, removed) under "Not in this release".
3. Write the notes in the structure of docs/templates/release-notes-template.md:
   - For clients: capabilities in plain language, written from the client's point of view.
   - For internal teams: behavior changes, known limitations, configuration, support notes.
   - Not in this release: one agreed wording per item, which the readiness package reuses.
   - Included work items: ID | Title | Pull request | Closed date.
4. Save to release/<initiative>-notes.md.

Rules:
- Cite only IDs you retrieved. Never describe unreleased work as available.
- No release dates or commitments that aren't in the sources; mark facts that need confirming [CONFIRM].
- Read only in Azure DevOps; the only file you write is the release notes.
