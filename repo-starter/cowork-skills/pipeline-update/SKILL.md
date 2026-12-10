---
name: pipeline-update
description: |
  Builds a stakeholder pipeline or progress update for a product initiative from backlog status and recent email and Teams. Use for weekly or monthly product updates, pipeline reports and leadership status packs. Use when the user asks for a "weekly pipeline update", "monthly product update", "leadership status pack", "progress report for <initiative>" or "pipeline report". Do NOT use for release or launch packages (use release-readiness), personal to-do lists, or customer-facing release notes.
metadata:
  category: productivity
  icon: DocumentBulletList
---
# Pipeline update

Sources, in order of authority: the latest backlog status or export; decisions recorded in email or
Teams during the period; the PRD for objectives.

## When to Use
- "Weekly pipeline update" or "monthly product update" for a product initiative
- "Leadership status pack" or "progress report for <initiative>"
- A stakeholder pipeline report built from backlog status plus recent email and Teams

## When NOT to Use
- Release or launch packages, go/no-go or readiness checks: use the release-readiness skill
- Personal to-do lists or task tracking
- Customer-facing release notes or marketing copy

## Workflow
1. **Confirm the initiative and reporting period.** Default period: since the last update; if no
   previous update is found, the last 7 days for a weekly update or the last 30 days for a monthly one.
   Ask one question only if the initiative is unclear.
2. **Find the latest backlog status or export** with OneDrive/SharePoint search (`SearchDrive`,
   `SearchM365`) and read it (`ReadFileContent`). Use the most recent version inside or just before the period.
3. **Search email and Teams in the period** (`ExecuteSql` on `messages`, `SearchM365`, Teams chat and
   channel messages) for decisions, scope or timescale changes, and their stated reasons.
4. **Read the PRD for objectives** (`SearchDrive` → `ReadFileContent`).
5. **Reconcile by the stated authority order:** backlog first, then email/Teams decisions, then the PRD.
   Where sources disagree, the backlog wins and the conflict is noted with both sources.
6. **Build the output** in the structure below, citing the source of each change.

## Output format
Structure (Word, one page; PowerPoint, three slides):
1. Progress since the last update (facts and counts)
2. What changed and why (scope, timescales), citing the source of each change
3. Risks and slippage, each with an owner role and next step
4. Decisions needed from stakeholders, each with a date

- **Default:** Word document, one page.
- **PowerPoint, three slides** when the user asks for a deck, slides or a pack.
- **File name:** `<Initiative>-pipeline-update-<YYYY-MM-DD>.docx` (or `.pptx`).
- **Optional stakeholder email:** created as a draft only, summarising the update with the file attached.

## Guardrails
- Never invent dates, numbers or reasons.
- Write "not recorded" when a source is silent.
- Plain business language.
- Draft emails only and never send without approval.
- **Missing backlog:** say so, ask the user where the latest status lives, or flag the update as
  built without backlog data; do not fill counts from other sources.
- **Conflicting sources:** the backlog wins; note the conflict and both sources in the update.
