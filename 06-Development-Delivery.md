# Phase 6 — Development & Delivery

**Artifact role:** The work, delivered · **Session segment:** Communicate (pipeline update); other demos optional · **Primary tool:** GitHub Copilot

---

## What happens in this phase

Engineering designs, builds, tests and prepares the capability for release using the approved requirements. Product keeps working with Engineering, UX, QA, Operations and the business to resolve questions and keep the delivered product aligned with the agreed objective.

**Output:** a tested, releasable capability that solves the validated business problem.

## Where PMs and POs lose time today

- Answering "where are we?" by hand: pipeline, progress, slippage, changed timescales.
- Translating defects and technical trade-offs into business impact.
- Re-explaining intent because a story was ambiguous.
- Business-built prototypes (Excel, Python, quick AI builds) arriving with an expectation that they'll be supported or productionized.

## Tool assignment (preliminary)

| Tool | Fit | What it does in this phase | Why this tool |
|---|---|---|---|
| GitHub Copilot + Azure DevOps MCP Server | ● Primary | Status for an epic or iteration: done, in progress, blocked, changed; explains a defect and its business impact | Delivery data lives in Azure DevOps and GitHub |
| GitHub Copilot cloud agent, started from Azure Boards | ● Primary (demo) | Turns a well-formed story into a branch and a draft pull request for engineers to review | Shows POs why story quality matters |
| Copilot Cowork | ◐ Supporting | Weekly pipeline update as a scheduled prompt | Recurring and multi-source |
| Microsoft 365 Copilot | ◐ Supporting | Summarizes stand-ups and review meetings; drafts replies to stakeholders about changes | The conversation about delivery is in Teams and Outlook |

## Example prompts

### 1. Where are we?
*GitHub Copilot, agent mode, Azure DevOps MCP Server, read only*

```text
Using the Azure DevOps MCP Server, report on Epic [#ID] for the current iteration:
- stories done, in progress and not started (counts and IDs)
- items blocked or at risk, with the reason recorded on the item
- scope changes since [date]: items added, removed or re-estimated
- anything with no activity in the last 10 working days
Keep it factual: cite IDs and don't speculate about causes that aren't recorded.
Write it to status/client-reporting-[date].md.
```

### 2. Explain a defect for the business
*GitHub Copilot*

```text
Read bug [#ID] with the Azure DevOps MCP Server and look at the code it refers to.
Explain for a product owner, in plain language: what the user experiences; which clients or report
types are affected; the likely cause, with how confident you are and why; and the options to fix it
or work around it. Don't change any code. List what an engineer should confirm.
```

This covers the production defect scenario from the earlier outline.

### 3. Hand a story to the Copilot cloud agent (optional demo)
*Azure Boards work item*

Steps: open the work item, select the GitHub icon, choose **Create a pull request with GitHub Copilot**, pick the GitHub repository and branch, add optional instructions, then select **Create**. Example instructions:

```text
Follow the acceptance criteria exactly and add unit tests for each criterion. Don't change the
existing standard reports. If a criterion is ambiguous, note the question in the pull request
description instead of guessing.
```

Know before you demo: GitHub repositories only (Azure Repos aren't supported); the Azure DevOps to GitHub connection uses the GitHub App; it takes about 5 to 15 minutes; once started it can't be cancelled; engineers review and merge the draft pull request.

### 4. Weekly pipeline update
*Copilot Cowork, scheduled prompt*

```text
Every Monday at 8:00 AM, build the client reporting pipeline update:
1. Read the latest status file and backlog export in [SharePoint folder].
2. Check my email and Teams from the last 7 days for decisions or changes to timescales about client
   reporting.
3. Produce a one-page Word update and a three-slide PowerPoint: progress, what changed and why,
   risks and slippage, decisions needed from stakeholders.
4. Draft (don't send) the email to [stakeholder group] with both attached.
Use my pipeline-update skill for the format. Ask before sending.
```

Cowork reads OneDrive and SharePoint, so save the status file from prompt 1 (or an Azure DevOps query export) to the folder it reads.

## Skills and agents to build

| Asset | Tool | Purpose |
|---|---|---|
| pipeline-update (custom skill) | Copilot Cowork | Fixed structure for progress, changes, risks and decisions, with tone per audience |
| delivery-status (custom agent) | GitHub Copilot | Read-only epic and iteration status from Azure DevOps, written to a status file |
| defect-explainer (agent skill) | GitHub Copilot | A business-impact explanation format for bugs |

**Starter: pipeline-update**, saved in OneDrive as /Documents/Cowork/skills/pipeline-update/SKILL.md

```markdown
---
name: pipeline-update
description: Builds a stakeholder pipeline or progress update for a product initiative from backlog status and recent email and Teams. Use for weekly or monthly product updates, pipeline reports and leadership status packs.
---
# Pipeline update
Sources, in order of authority: the latest backlog status or export; decisions recorded in email or
Teams during the period; the PRD for objectives.
Structure (Word, one page; PowerPoint, three slides):
1. Progress since the last update (facts and counts)
2. What changed and why (scope, timescales), citing the source of each change
3. Risks and slippage, each with an owner role and next step
4. Decisions needed from stakeholders, each with a date
Rules: never invent dates, numbers or reasons; write "not recorded" when a source is silent;
plain business language; draft emails only and never send without approval.
```

**Templates for this phase:** repo-starter/docs/templates/ (status-update-template.md, defect-explainer-template.md); repo-starter/status/; repo-starter/.github/agents/delivery-status.agent.md; repo-starter/cowork-skills/pipeline-update/SKILL.md

## Examples worth borrowing

| Item | What to borrow | Change for your team |
|---|---|---|
| roundup (plugin) | Learns your writing style from one to three past updates, then drafts status for each audience from GitHub activity, email, Teams and calendar | Runs in Copilot CLI and needs Work IQ for Microsoft 365 data [VERIFY availability at WTW]; the GitHub-side counterpart of the pipeline-update skill |
| One Shot Feature Issue Planner (agent) | Turns one request into an issue-ready plan for the cloud agent, with assumptions labeled | Check its assumptions before assigning the item to Copilot |
| Azure DevOps skills samples (Microsoft) | boards-team-active-work lists a team's active items with dependencies, priorities and sprint; pipelines-build-summary explains recent and failed builds | Ready-made skills for prompt 1 against a real project |
| AI Work Item Assistant (Azure Boards extension, Microsoft) | Work Item Insights: ask a question about one work item to summarize the discussion, pull out decisions and risks, and track progress | Good for the defect explanation demo without leaving Boards |
| Azure DevOps MCP Server example prompts (Microsoft) | Triage Work: set clear rules, propose iteration changes, and show them before updating anything | The same preview-then-approve pattern as ado-story-writer |

**roundup (plugin)**

https://awesome-copilot.github.com/plugin/roundup/

**One Shot Feature Issue Planner (agent)**

https://awesome-copilot.github.com/agent/one-shot-feature-issue-planner/

**Azure DevOps skills samples (Microsoft)**

https://github.com/microsoft/azure-devops-skills

**AI Work Item Assistant (Azure Boards extension, Microsoft)**

https://marketplace.visualstudio.com/items?itemName=MS-DAW-TCA.workitem-assistant-extension-external

**Azure DevOps MCP Server example prompts (Microsoft)**

https://github.com/microsoft/azure-devops-mcp/blob/main/docs/EXAMPLES.md

## Running example: client reporting

- **Show:** prompt 1 on the demo epic, then the finished output of a pre-run Cowork pipeline update (prompt 4), since Cowork tasks can run for minutes to hours.
- **Optional:** prompt 2 on an active bug in the demo project, for example "Report request appears lost if the user leaves the page before generation completes" or the month-end reconciliation timeout for large clients.
- **Other teams:** legacy applications with long backlogs use the same status prompt. For business-built prototypes, the conversation is governance: route them through intake (Phase 1) rather than straight to production.

## Human checkpoint

- Engineers own code review and merging; the PO owns what goes to stakeholders.
- Status must be factual and traceable to work items.

## Following along without the tools

- Paste a sample iteration export into Copilot Chat and ask for the four sections of prompt 1.

## To build

- [ ] Demo epic with realistic states, including one blocked and one stale item
- [ ] Sample bug for the defect explanation
- [ ] If showing the cloud agent: a GitHub repository connected to the demo Azure DevOps project through the GitHub App
- [ ] Pre-run the Cowork pipeline update and keep the output ready

## Sources

**Use GitHub Copilot with Azure Boards (Microsoft Learn)**

https://learn.microsoft.com/en-us/azure/devops/boards/github/work-item-integration-github-copilot?view=azure-devops

**GitHub Copilot cloud agent (GitHub Docs)**

https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent

**Enable AI assistance with the Azure DevOps MCP Server (Microsoft Learn)**

https://learn.microsoft.com/en-us/azure/devops/mcp-server/mcp-server-overview?view=azure-devops

**Copilot Cowork common questions: scheduled prompts and limitations (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/cowork/cowork-faq
