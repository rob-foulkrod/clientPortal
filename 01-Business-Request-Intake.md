# Phase 1 — Business Request / Intake

**Artifact role:** The ask · **Session segment:** Get the idea, then vet it · **Primary tools:** Microsoft 365 Copilot Chat; GitHub Copilot with the Azure DevOps MCP Server

---

## What happens in this phase

The business submits a request, ideally through Azure DevOps but often by email, in a meeting or through another team channel. A useful request describes the problem or opportunity, the desired outcome, affected users, business value and any supporting data. The business isn't expected to design the solution.

**Output:** an initial request with enough context for Product to begin discovery.

## Where PMs and POs lose time today

- Raising a new initiative without knowing that something similar is already in the backlog, in progress, or was rejected before. Long-running applications with years of backlog history make this worse.
- Requests arrive in every shape (a one-line email, a meeting comment, a legislative change) and have to be retyped into the intake template.
- The same context is recreated later for estimation, the PRD, epics and stories.

## Tool assignment (preliminary)

| Tool | Fit | What it does in this phase | Why this tool |
|---|---|---|---|
| GitHub Copilot + Azure DevOps MCP Server | ● Primary | Searches work items of every type and state for duplicates, related requests, dependencies, past decisions and rejected requests | The history lives in the backlog, including comments |
| Microsoft 365 Copilot (Chat) | ● Primary | Pulls the idea together from email, meetings, chats and files; turns it into a search brief; finds promises, reviews and decisions that never reached the board; maps the request to the intake fields and drafts questions for the requester | The idea, and the conversation about it, live in Microsoft 365 |
| Copilot Cowork | ○ Optional | Event-driven triage: when a request email arrives, drafts the intake summary and a reply with clarifying questions for your approval | Repeatable, multi-step, acts on email with approval |

**Alternative path:** if WTW has deployed the Azure DevOps Work Items Copilot connector, Microsoft 365 Copilot can also search work items. The connector indexes fields such as title, description, state and tags but not comments, so rejection reasons recorded only in comments won't appear.

## Example prompts

### 1. Start from the request and what's behind it
*Microsoft 365 Copilot Chat (Work)*

```text
[Requester] sent me a request about [topic] on [date]. Summarize what they're asking for, in their own words.
Then search my email, Teams chats and channels, meeting notes and files since [date] for what
[clients, account managers, operations, support] have said about the same problem.
Group it into themes. For each theme: what's being said, who is saying it, roughly how often it
comes up, and the sources with dates.
Finish with one line: does the evidence support the request, add to it, or contradict it?
Don't propose a solution.
```

### 2. Build a search brief
*Microsoft 365 Copilot Chat, same chat*

The search brief is the key from the idea to "does it already exist?": an idea that hasn't been raised has no ID to search for, and every team calls the same need something different.

```text
Before we look for what already exists, turn the request into a search brief, using the wording from the themes above. Don't search yet.
1. The need in one sentence, in the requester's words.
2. The words each group would use for the same need: [the groups involved].
3. The products, reports, systems, teams and clients it names or implies.
4. Who is likely to have discussed it before, by role.
5. A time window to search, and why.
Return it as a short table I can paste into any tool.
```

### 3. Check what already exists
*GitHub Copilot, agent mode, Azure DevOps MCP Server in read-only mode*

```text
Using the Azure DevOps MCP Server, search project [PROJECT] for work items of any type and any
state (including Closed and Removed) related to the need and every term in the search brief
below, not only the requester's words.

Return a table: ID | Type | Title | State | Last changed | How it relates (one line).
Then group the results into:
- possible duplicates
- related or dependent work
- rejected, or closed without delivery (include the reason if a field or comment records one)
- past decisions

Rules: read only; don't create or change anything. Cite only work items you retrieved.
If a reason or decision isn't recorded, write "not recorded".
Finish with the questions I should ask the requester before raising a new initiative.

[paste the need and the search brief]
```

### 4. Find promises, reviews and decisions outside the backlog
*Microsoft 365 Copilot Chat (Work), same chat as prompts 1 and 2*

```text
Use the search brief to find emails, Teams chats, meeting notes and documents from [time window].
Group what you find: promises made to clients; reviews and decisions, and who made them; earlier
attempts and what happened to them; evidence; people involved.
Cite each source. Don't infer decisions that aren't written down.
Then flag anything that conflicts with the backlog findings pasted below.

[paste the table from prompt 3]
```

### 5. Shape a loose request into the intake fields
*Microsoft 365 Copilot Chat or Copilot in Word*

```text
SOURCE  The request below is the only source.
FORMAT  Map it to our intake fields: Problem; Who is affected and how many; Supporting data;
        Desired outcome; Business value; Needs technology support (Yes / No / Unsure);
        What happens if we do nothing.
RULES   Use the requester's own words where possible. Write "Not stated" for anything the
        request doesn't cover. Don't propose a solution.
CHECK   Then list the five questions I should ask the requester to complete the intake.

[paste the request]
```

### 6. Triage new requests automatically (optional)
*Copilot Cowork, event-driven task*

```text
When an email arrives with "New request" in the subject, read it and its attachments and use my
intake-triage skill to map it to our intake fields. Check my email and Teams for earlier
discussion of the same topic. Save the intake summary to [SharePoint folder] and draft (don't
send) a reply to the sender with the open questions. Ask me before sending anything.
```

## Skills and agents to build

| Asset | Tool | Purpose |
|---|---|---|
| backlog-scout (custom agent) | GitHub Copilot | Read-only backlog search with a fixed output: duplicates, related work, rejected requests, decisions |
| intake-triage (custom skill) | Copilot Cowork | Maps any incoming request to the team's intake fields and drafts clarifying questions |
| Intake Coach (Agent Builder agent) | Microsoft 365 Copilot | Holds the intake template and two good examples; helps a requester write a stronger ask before submitting |

**Starter: backlog-scout**, saved as .github/agents/backlog-scout.agent.md

```markdown
---
name: backlog-scout
description: Searches Azure DevOps work items for duplicates, related work, rejected requests and past decisions before a new initiative is raised. Read only.
tools: ["read", "search", "ado-remote-mcp/*"]
---
You help a product owner check what already exists before a new request is raised.
- Search every work item type and state, including Closed and Removed.
- Report: possible duplicates; related or dependent work; rejected or closed without delivery,
  with the recorded reason; past decisions.
- Cite the work item ID for every finding. Never invent IDs, reasons or decisions.
- Never create, update or delete work items.
- Finish with the questions the product owner should ask the requester.
```

Pair this agent with the read-only MCP configuration so it can't change work items even if asked. The read tools it needs are wit_work_item, wit_backlog, wit_query and search_workitem. [VERIFY the names in your server's tool list; the local and remote servers are being aligned.]

**Templates for this phase:** repo-starter/docs/templates/intake-template.md; repo-starter/.github/agents/backlog-scout.agent.md; repo-starter/cowork-skills/intake-triage/SKILL.md; repo-starter/m365-copilot/intake-coach.md

## Examples worth borrowing

| Item | What to borrow | Change for your team |
|---|---|---|
| SE: Product Manager (agent) | Its question-first opening: who the user is, their workflow today, where it breaks, what it costs, and the success measure with a target | Drop its mandatory GitHub labels and sizing rules; keep the questions as the intake checklist |
| AVM Owner Triage (agent) | A triage pattern: a quick or deep pass, a split between work Copilot can take and work a person must take, and no comments or assignments without approval | Built for Azure module repositories; use it as the model for backlog-scout, not as an install |
| AI Work Item Assistant (Azure Boards extension, Microsoft) | Turns an idea or a pasted request into draft work items with a title, description and acceptance criteria; you choose a draft before saving. Works inside Boards, so requesters never leave Azure DevOps | An admin connects it to an Azure OpenAI resource. It's installed in the demo organization |
| Spec Kit: Agentic Idea Assessment (GitHub) | The intake and research steps: capture the idea from text, a URL or a ticket, then gather evidence for and against it, with sources and a confidence level | Developer tooling; borrow the steps and the rule that research must include evidence against the idea |
| Azure DevOps skills samples (Microsoft) | boards-work-item-summary summarizes one work item with its links and comments, which is how a PO reads history before raising something new | Small sample set, but written by the Azure DevOps team against the same MCP server |

**SE: Product Manager (agent)**

https://awesome-copilot.github.com/agent/se-product-manager-advisor/

**AVM Owner Triage (agent)**

https://awesome-copilot.github.com/agent/azure-verified-modules-owner-triage/

**AI Work Item Assistant (Azure Boards extension, Microsoft)**

https://marketplace.visualstudio.com/items?itemName=MS-DAW-TCA.workitem-assistant-extension-external

**Spec Kit: Agentic Idea Assessment (GitHub)**

https://github.github.com/spec-kit/reference/agentic-assessment.html

**Azure DevOps skills samples (Microsoft)**

https://github.com/microsoft/azure-devops-skills

## Running example: client reporting

- **The ask as received:** clients navigate the application, pick a report and a period, then wait several minutes; they're limited to about five standard reports; anything else is fulfilled manually by internal teams.
- **Show:** steps S1 to S5 of Skilling-Plan-Epic-5622.md. The idea comes from the evidence pack (sample-content/pre-5622-evidence). The board check finds that Epic 5622 was already logged, the 2025 pilot stopped by D-002 and the related client requests. The Microsoft 365 check finds a promise to Woodgrove Bank that conflicts with D-002. The intake for 5622 comes last.
- **Deliberately brief variant:** "We need a new module because of the legislative change." Prompt 5 returns mostly "Not stated", which is the point: the gaps become the conversation with the requester.
- **Other teams' version of the ask:** an intake form, a meeting note, an email thread or a regulatory bulletin. The same moves apply: pull the idea together, build the search brief, check the board and Microsoft 365, map to fields, list the questions.

## Human checkpoint

- The PO decides whether a request is a duplicate, an extension of existing work or genuinely new.
- The PO decides what to do about a promise already made to a client; Copilot only finds it.
- Open any item Copilot labels "rejected" and confirm it; a Closed state isn't always a rejection.
- Nothing is created in the backlog in this phase.

## Following along without the tools

- Run prompt 5 in Copilot Chat on the brief request.
- Paste a sample backlog export into Copilot Chat and apply prompt 3's output rules to it.

## To build

- [x] ClientPortal backlog in Azure DevOps, with Epic 5622
- [x] Evidence pack for the client reporting idea: sample-content/pre-5622-evidence
- [ ] The brief legislative request
- [ ] Test backlog-scout against the remote Azure DevOps MCP Server in read-only mode
- [ ] Confirm WTW's intake field names so prompt 5 matches their template

## Sources

**Set up the remote Azure DevOps MCP Server (Microsoft Learn)**

https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server?view=azure-devops

**Azure DevOps Work Items connector overview (Microsoft Learn)**

https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/azure-devops-work-items-overview

**Creating custom agents for Copilot cloud agent (GitHub Docs)**

https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-custom-agents

**Copilot Cowork common questions: event-driven tasks and custom skills (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/cowork/cowork-faq
