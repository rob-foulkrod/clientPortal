# Templates

One template per artifact the lifecycle needs. Each works for any team's version of the artifact: a PRD, business case or feature brief all use the definition template. Copy the template, fill it in, and save the copy where the last column says.

**Conventions used in every template**
- [square brackets] are placeholders to replace.
- Mark anything the sources don't cover [OPEN QUESTION] (or "Not stated" in intake, "not recorded" in status). Don't invent numbers, dates, names or commitments.
- Success measures always have a baseline, a target and a data source; a missing baseline is [BASELINE NEEDED].
- Facts in release material that need checking are marked [CONFIRM].
- Acceptance criteria use Given / When / Then; stories pass INVEST.
- Readiness artifacts say whether each part is client-facing or internal.

| Template | Phase | Used by (prompt, skill or agent) | Where the filled-in copy goes |
|---|---|---|---|
| intake-template.md | 1 Intake | Phase 1 prompt 3; intake-triage skill (Cowork); backlog-scout agent (What already exists); Intake Coach | Initiative description in Azure DevOps, or the initiative's SharePoint folder |
| discovery-interview-guide.md | 2 Discovery | discovery-pack skill (Cowork); Phase 2 prompt 4 | Initiative's SharePoint folder, one per stakeholder group |
| discovery-findings-template.md | 2 Discovery | discovery-pack skill; Facilitator summary (Phase 2 prompt 3) | Initiative's SharePoint folder |
| discovery-question-log.md | 2 Discovery | discovery-pack skill (as Excel) | Initiative's SharePoint folder |
| prd-template.md | 3 PRD | Phase 3 prompts 1 and 3; prd-drafter skill; PRD Coach (Agent Builder) | docs/prd/<initiative>.md, and the Word copy on SharePoint |
| prd-challenge-checklist.md | 4 Review | Phase 4 prompts 1 and 2; prd-challenger skill (Cowork and GitHub Copilot) | Next to the PRD |
| review-pre-read-template.md | 4 Review | Phase 4 prompts 3 and 5; review-pack skill | Next to the PRD |
| decision-log-template.md | 4 onward | Phase 4 prompts 4 and 5; review-pack skill (as Excel) | Next to the PRD; approved decisions also on the initiative |
| user-story-template.md | 5 Stories | Phase 5 prompt 2; ado-story-writer agent; acceptance-criteria skill | Inside the backlog draft, then Azure DevOps |
| backlog-draft-template.md | 5 Stories | ado-story-writer agent (Step 3); Phase 5 prompt 2 | docs/backlog-drafts/<feature-name>.md |
| definition-of-ready-and-done.md | 5 and 6 | .github/copilot-instructions.md; ado-story-writer agent | Team wiki or this folder |
| trace-report-template.md | 5 Stories | Phase 5 prompt 4; trace-checker agent | docs/backlog-drafts/<initiative>-trace.md |
| status-update-template.md | 6 Delivery | Phase 6 prompts 1 and 4; delivery-status agent; pipeline-update skill | status/<initiative>-<yyyy-mm-dd>.md, then the SharePoint folder Cowork reads |
| defect-explainer-template.md | 6 Delivery | Phase 6 prompt 2; defect-explainer skill | Bug comment in Azure DevOps, or status/ |
| release-notes-template.md | 7 Readiness | Phase 7 prompt 1; release-notes skill | release/<initiative>-notes.md |
| client-presentation-outline.md | 7 Readiness | Phase 7 prompt 2; release-readiness skill | Release SharePoint folder |
| client-faq-and-talking-points.md | 7 Readiness | Phase 7 prompts 2 and 3; release-readiness skill | Release SharePoint folder |
| job-aid-template.md | 7 Readiness | Phase 7 prompt 2; release-readiness skill | Release SharePoint folder |
| operations-process-template.md | 7 Readiness | Phase 7 prompt 2; release-readiness skill | Release SharePoint folder |
| support-kb-article-template.md | 7 Readiness | Phase 7 prompt 2; release-readiness skill | Support knowledge base |
| release-email-template.md | 7 Readiness | Phase 7 prompt 2; release-readiness skill | Outlook draft, sent after approval |
| success-measure-tracker.md | 3 to 8 | Phase 3 prompt 1 (success measures); Phase 8 prompt 1; post-release-review skill | Initiative's SharePoint folder (Excel) |
| post-release-review-template.md | 8 Measure | Phase 8 prompts 3 and 5; post-release-review skill | Initiative's SharePoint folder; follow-ups to intake |

To make Copilot use your own template instead, replace the file here (GitHub Copilot) or name your Word template in the prompt (Microsoft 365 Copilot and Cowork).
