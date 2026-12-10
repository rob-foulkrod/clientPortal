# Cowork skills

Starter custom skills for Copilot Cowork, one folder per skill. Upload each SKILL.md to OneDrive at:

/Documents/Cowork/skills/<name>/SKILL.md

For example /Documents/Cowork/skills/pipeline-update/SKILL.md. Cowork picks skills up at the start of each session (up to 50 per person). Then name the skill in a prompt ("use my pipeline-update skill").

| Skill | Phase | Used in | Starter source |
|---|---|---|---|
| intake-triage | 1 Intake | Phase 1 prompt 4 (event-driven triage) | Written for this starter (named in 01) |
| discovery-pack | 2 Discovery | Phase 2 prompt 4 | Copied from 02 |
| prd-drafter | 3 PRD | Phase 3 prompt 4 | Written for this starter (named in 03) |
| prd-challenger | 4 Review | Phase 4 prompt 1 as a skill | Copied from 04; the same file is in .github/skills/ |
| review-pack | 4 Review | Phase 4 prompt 5 | Written for this starter (named in 04) |
| pipeline-update | 6 Delivery | Phase 6 prompt 4 (scheduled) | Copied from 06 |
| release-readiness | 7 Readiness | Phase 7 prompt 2 | Copied from 07 |
| post-release-review | 8 Measure | Phase 8 prompt 5 (30/60/90-day check-ins) | Copied from 08 |

The matching document structures are in docs/templates/. Cowork reads OneDrive and SharePoint, not this repository, so to have a skill follow a template exactly, save the template (or your own Word version) to SharePoint and name it in the prompt.

Microsoft doesn't validate custom skills, so test each one on sample data before relying on it.
