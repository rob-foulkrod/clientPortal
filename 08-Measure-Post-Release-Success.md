# Phase 8 — Measure Post-Release Success

**Artifact role:** The update → the next ask · **Session segment:** Measure post-release success · **Primary tool:** Microsoft 365 Copilot (Analyst, Researcher)

---

## What happens in this phase

After release, Product returns to the intended outcome and the success measures defined in the PRD. The PM or PO gathers the available feedback and evidence (usage data, support requests, operational effort, client input) to judge whether the delivered change achieved the expected result. AI summarizes the signals, identifies gaps and open questions, and supports the next product decision.

**Output:** a post-release assessment that compares results with the intended outcome, highlights gaps and open questions, and recommends the next product decision.

**Example success signals from the use case**

- fewer ad hoc reporting requests fulfilled manually by internal teams
- client adoption of customizable, saved and scheduled reports
- report generation time, completion rate and failure rate
- client feedback and support tickets related to reporting
- client retention or satisfaction indicators, where available

## Where PMs and POs lose time today

- The success measures were never baselined (prevent this in Phase 3).
- Evidence is spread across analytics exports, support tickets, Operations input and client email.
- The review happens once, late, or not at all.

## Tool assignment (preliminary)

| Tool | Fit | What it does in this phase | Why this tool |
|---|---|---|---|
| Microsoft 365 Copilot: Analyst and Copilot in Excel | ● Primary | Compares usage and operational data with the PRD's success measures and baselines | The data arrives as exports and spreadsheets |
| Microsoft 365 Copilot: Researcher | ● Primary | Groups client feedback, support notes and Operations input into cited themes | Feedback is spread across Microsoft 365 |
| Copilot Cowork | ◐ Supporting | Assembles the assessment and leadership summary; runs scheduled 30, 60 and 90-day check-ins | Recurring, multi-artifact |
| GitHub Copilot + Azure DevOps MCP Server | ◐ Supporting | Finds defect and feedback trends linked to the feature; drafts follow-up work items for review | Closes the loop into the backlog |

## Example prompts

### 1. Compare results with the success measures
*Analyst agent, with the data files attached*

```text
Compare the attached post-release data (usage export, request log, generation-time log) with the
success measures in [PRD, "Success measures" section].
For each measure give the baseline, target, actual, direction, and whether the data is enough to judge.
Show your calculations. Flag data gaps and anything besides the release that could explain the
result (seasonality, client mix, a concurrent change). Where the data is insufficient, say so and
don't draw a conclusion.
```

### 2. Theme the feedback
*Researcher agent, work content only*

```text
Using work content only, find client feedback, support tickets, Operations notes and internal
discussion about client reporting since [release date]. Group it into themes. For each theme give
how often it appears, short example quotes with citations, which success measure it relates to, and
whether it's new since the release. List unexpected behavior and questions that need follow-up.
```

### 3. Draft the assessment, not the decision
*Copilot in Word or Copilot Chat*

```text
From [Analyst results] and [Researcher themes], draft a one-page post-release assessment: intended
outcome; what happened, measure by measure; gaps and open questions; and the options (iterate,
expand, adjust scope, stop) with the evidence for and against each. Mark it DRAFT FOR PM/PO DECISION.
Don't choose an option.
```

### 4. Close the loop into the backlog
*GitHub Copilot, Azure DevOps MCP Server*

```text
Find bugs and feedback items tagged "client-reporting" that were created since [release date].
Group them by the user story they relate to. Draft, in markdown and without creating anything,
follow-up work items for the top three gaps, each citing its evidence, so I can review them and
raise them through intake.
```

### 5. Schedule the checkpoints
*Copilot Cowork, three scheduled prompts*

```text
Set up three scheduled tasks, at 30, 60 and 90 days after [release date]. Each time, run my
post-release-review skill on the files in [SharePoint folder] and the last 30 days of email and
Teams about client reporting. Produce the assessment (Word) and a three-slide leadership summary,
and draft (don't send) the email to [sponsor].
```

## Skills and agents to build

| Asset | Tool | Purpose |
|---|---|---|
| post-release-review (custom skill) | Copilot Cowork | Measure-by-measure structure, options with evidence, decision left to the PM/PO |
| Success-measure tracker (Excel template) | Microsoft 365 Copilot | Baseline, target and actual per measure; started in Phase 3, updated here |

**Starter: post-release-review**, saved in OneDrive as /Documents/Cowork/skills/post-release-review/SKILL.md

```markdown
---
name: post-release-review
description: Assesses whether a released product change achieved its intended outcome by comparing evidence with the PRD's success measures. Use for post-release reviews, 30/60/90-day checks and outcome reports.
---
# Post-release review
Inputs: the PRD success measures and baselines; usage and operational data; feedback and support evidence.
1. Measure by measure: baseline, target, actual, direction, confidence in the data.
2. Feedback themes linked to measures, with citations.
3. Gaps, unexpected behavior, open questions.
4. Options (iterate, expand, adjust scope, stop) with the evidence for and against each.
Rules: never choose the option; label the output DRAFT FOR PM/PO DECISION; show calculations;
say when the data is insufficient; draft emails only.
```

**Templates for this phase:** the Success Measures sheet in templates/Product-Lifecycle-Trackers.xlsx; repo-starter/docs/templates/ (success-measure-tracker.md, post-release-review-template.md); repo-starter/cowork-skills/post-release-review/SKILL.md

## Examples worth borrowing

| Item | What to borrow | Change for your team |
|---|---|---|
| Use the Analyst agent, MS-4019 lab exercise (Microsoft Learning) | A complete Analyst exercise on post-pilot survey results, with a downloadable workbook and prompts for trends, averages by category, comment themes, charts and a findings report with recommendations | Swap the pilot survey for the before-and-after reporting dataset; the prompt set carries over almost unchanged |
| Scenario Library: Collect and share product feedback (Microsoft Adoption) | Find themes across feedback, analyze survey and usage data with Agent Mode in Excel, then build the readout deck and stakeholder email | Uses Copilot Studio for customer-data enrichment; the remaining steps work without it |
| Spec Kit: Agentic Idea Assessment (GitHub) | The decide step's go, needs clarification or stop verdict, reused for continue, iterate or retire | Feed the findings into a new intake for Phase 1 |

Awesome GitHub Copilot has nothing strong for this phase yet.

**Use the Analyst agent, MS-4019 lab exercise (Microsoft Learning)**

https://microsoftlearning.github.io/MS-4019-Transform-your-everyday-business-processes-with-agents/Instructions/Labs/M02-explore-prebuilt-microsoft-365-copilot-agents/03-exercise-analyst-agent.html

**Scenario Library: Collect and share product feedback (Microsoft Adoption)**

https://adoption.microsoft.com/en-us/scenario-library/marketing/collect-and-share-product-feedback/

**Spec Kit: Agentic Idea Assessment (GitHub)**

https://github.github.com/spec-kit/reference/agentic-assessment.html

## Running example: client reporting

- **Show:** Analyst on a synthetic before-and-after dataset (manual ad hoc requests per month, generation time, failure rate, adoption of saved and scheduled reports), then Researcher on a small set of synthetic feedback notes with no client names.
- **Deliberately brief variant:** for the legislative module, the measures are different: deadline met, error rates, manual workarounds still in use.
- **Other teams:** any change with a stated outcome; the hard part is usually that no baseline was captured.

## Human checkpoint

AI summarizes and surfaces patterns; the PM/PO validates the evidence and makes the product decision. Findings feed back into discovery and the product backlog, which is Phase 1 again.

## Following along without the tools

- Use Copilot in Excel on the sample dataset, and Copilot Chat on pasted feedback notes.

## To build

- [ ] Synthetic post-release dataset with baselines matching the sample PRD's success measures
- [ ] Synthetic feedback notes (no client names)
- [ ] Build and test the post-release-review skill

## Sources

**Get started with Analyst (Microsoft Support)**

https://support.microsoft.com/en-us/microsoft-365-copilot/get-started-with-analyst-in-microsoft-365-copilot

**Researcher agent in Microsoft Copilot (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/manage/researcher-agent

**Copilot Cowork common questions: scheduled prompts (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/cowork/cowork-faq

**Set up the remote Azure DevOps MCP Server (Microsoft Learn)**

https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server?view=azure-devops
