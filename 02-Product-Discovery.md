# Phase 2 — Product Discovery

**Artifact role:** The ask → the definition · **Session segment:** Shape the ask into a clear definition (part 1) · **Primary tool:** Microsoft 365 Copilot (Researcher, Analyst, Facilitator)

---

## What happens in this phase

Product works with business and technical stakeholders to validate the problem, understand client needs, identify constraints and decide what must be settled before defining a solution.

**Output:** a validated problem statement, user needs, constraints, assumptions, dependencies, decisions and open questions.

## Where PMs and POs lose time today

- Evidence is scattered across mailboxes, meetings, support notes and spreadsheets.
- Discovery interviews produce notes that nobody consolidates.
- Technical questions ("why does a report take minutes to generate?") wait for an engineer's time.
- The conversation jumps to a solution before the problem is validated.

## Tool assignment (preliminary)

| Tool | Fit | What it does in this phase | Why this tool |
|---|---|---|---|
| Microsoft 365 Copilot: Discovery Partner agent | ● Primary | Works out the discovery questions with the PM: starts from the PM's own questions, suggests what to add, remove and change, and locks the list only when the PM says so | The PM's judgement plus Copilot's breadth, one @ away in any chat |
| Microsoft 365 Copilot: Researcher | ● Primary | Answers the discovery questions in a cited report built from work content and, where useful, the web | The evidence is spread across Microsoft 365 |
| Microsoft 365 Copilot: Analyst and Copilot in Excel | ● Primary | Sizes the problem: manual request volume, handling effort, most-requested fields | The numbers live in spreadsheets and exports |
| Microsoft 365 Copilot: Facilitator | ◐ Supporting | Captures discovery interviews (notes, decisions, open questions) and turns them into a Word summary | Discovery happens in meetings |
| Copilot Cowork | ◐ Supporting | Builds the discovery pack: question log, interview guides, draft invitations, findings template | Several artifacts plus scheduling, with approval |
| GitHub Copilot (Chat on GitHub, Copilot Spaces) | ○ Optional | Lets a PO ask the codebase about current behavior and constraints in plain language | Technical facts live in the repository |

## Example prompts

### 1. Work out the discovery questions together
*Discovery Partner agent: in a Copilot chat that already holds the request and what you've found, type @ and choose Discovery Partner. Its instructions are in repo-starter/m365-copilot/discovery-partner.md.*

```text
We're starting discovery on [request]. These are the questions I already see:
[your questions]
What should we add, remove or change?
```

The agent replies with numbered Add, Remove and Change suggestions. Answer by number (for example "Accept A1 and C2, reject R1, and add a question about data freshness") for as many rounds as you need, then:

```text
Lock the list and give me the question log and the must-answer questions.
```

No agent? Run the first prompt in Copilot Chat with this first line: "Act as my discovery partner: suggest what to add, remove and change in my questions, check them against value, usability, feasibility and business viability, number each suggestion and wait for my decisions."

### 2. Answer the discovery questions
*Researcher agent. Researcher may ask clarifying questions first; answer them to steer the report.*

```text
Research the client reporting problem described in [intake summary].
Use our work content (email, meetings, chats, files) first. Use the web only for general practice
on self-service reporting, and label web findings separately.

Answer each question with evidence and citations:
1. What reports are clients running today, and what are the existing standard reports?
2. Which ad hoc reports and fields are requested most often?
3. How many manual requests do internal teams fulfill, and how much effort do they take?
4. Do clients need on-demand, scheduled, emailed, downloadable or dashboard reporting?
5. What performance, data-retention, privacy and security limits apply?
6. What measurable outcome would define success?

Where evidence is thin or conflicting, say so. Finish with assumptions, dependencies,
decisions needed and open questions, each with a suggested owner role.
```

The six questions are the examples from the use case. Replace them with the must-answer list from prompt 1, or with your own team's list.

### 3. Size the problem
*Analyst agent, with the request log attached*

```text
Analyze the attached ad hoc report request log.
- Count requests per month and per client segment, and show the trend.
- Rank the most requested fields and report types that the standard reports don't cover.
- Estimate total handling effort from the effort column and show the calculation.
- Before drawing conclusions, flag data quality issues: blanks, duplicates, inconsistent categories.
Give me three findings for a problem statement, each with its supporting number.
```

### 4. Capture a discovery interview
*Facilitator in a scheduled Teams meeting; turn on transcription if you want to prompt it after the meeting*

```text
@Facilitator, track the needs, decisions and open questions in this discussion about client reporting.
```

```text
@Facilitator, create a Word document summarizing this discovery session: needs we heard, by role;
constraints; assumptions; decisions; open questions with owners.
```

### 5. Build the discovery pack
*Copilot Cowork*

```text
Build a discovery pack for the client reporting initiative from [intake summary] and [Researcher report]:
1. A question log in Excel: question, why it matters, who can answer (role), status.
2. A 30-minute interview guide in Word for client-facing teams, and one for Operations.
3. Draft (don't send) interview invitations over the next two weeks; show me the proposed times first.
4. A one-page findings template I can fill in after each interview.
Use my discovery-pack skill for the formats. Ask before sending or scheduling anything.
```

### 6. Ask the codebase (optional)
*GitHub Copilot Chat on GitHub, or a Copilot Space that includes the repository*

```text
Explain in plain language for a product owner: how is a client report generated today in this
repository? Is it synchronous or queued? Where are the standard reports defined, and how many are
there? What could make generation take several minutes? Point to the files you used and say what
you couldn't determine from the code.
```

## Skills and agents to build

| Asset | Tool | Purpose |
|---|---|---|
| Discovery Partner (Agent Builder agent) | Microsoft 365 Copilot | Works out the discovery questions with the PM in rounds (add, remove, change) until the PM locks the list. Instructions in repo-starter/m365-copilot/discovery-partner.md |
| discovery-pack (custom skill) | Copilot Cowork | Question log, interview guides and findings template in the team's formats |
| Initiative home (Copilot Project or Copilot Workspace) | Microsoft 365 Copilot | One place for the initiative's files and conversations so later phases start from them. [VERIFY availability in WTW's tenant] |
| Product context Space (Copilot Spaces) | GitHub Copilot | Repository, PRD draft and notes curated so POs can ask technical questions |

**Starter: discovery-pack**, saved in OneDrive as /Documents/Cowork/skills/discovery-pack/SKILL.md

```markdown
---
name: discovery-pack
description: Builds a product discovery pack (question log, interview guides, findings template) from an intake summary. Use when asked to prepare or organize discovery for a product request.
---
# Discovery pack
Inputs: the intake summary and any research already done.
1. Question log (Excel): Question | Why it matters | Who can answer (role) | Evidence found? | Status.
   Cover six areas: current usage; unmet requests; manual effort; delivery preferences;
   constraints (performance, retention, privacy, security); the success measure.
2. Interview guide (Word): one per stakeholder group, 30 minutes, open questions only.
3. Findings template (Word): needs by role, constraints, assumptions, decisions, open questions.
Rules: don't invent evidence or numbers; mark unknowns as OPEN QUESTION.
Never send email or schedule meetings without approval.
```

**Templates for this phase:** repo-starter/docs/templates/ (discovery-interview-guide.md, discovery-question-log.md, discovery-findings-template.md); templates/Discovery-Findings-Template.docx; the Question Log sheet in templates/Product-Lifecycle-Trackers.xlsx; repo-starter/cowork-skills/discovery-pack/SKILL.md; repo-starter/m365-copilot/discovery-partner.md

## Examples worth borrowing

| Item | What to borrow | Change for your team |
|---|---|---|
| meeting-minutes (skill) | A fixed layout for interview and workshop notes: decisions with a one-line rationale, action items with an owner and due date, and a parking lot for open items | Facilitator covers much of this in Teams; use the layout for the decision log |
| create-technical-spike (skill) | A time-boxed write-up of one open question, with an owner, status and deadline | Written for engineers; reframe it as a discovery question (for example, "which delivery modes do clients use today?") |
| Spec Kit: Agentic Idea Assessment (GitHub) | The define and shape steps: users, problem, goals, non-goals, metrics and cost of inaction, then options compared by trade-off. Unsourced claims stay marked as assumptions | Maps closely to the six discovery questions; reword its headings to WTW's discovery template |
| Scenario Library: Draft a product strategy document (Microsoft Adoption) | Microsoft's own prompt sequence: Outlook to summarize a customer's feedback, Teams to pull technical considerations from a meeting, Researcher to draft from a template plus named files | Written for product strategy; the same sequence works for a discovery pack |
| Scenario Library: Collect and share product feedback (Microsoft Adoption) | Summarize interviews, find themes across meeting notes, and draft a follow-up survey in Forms | Uses Copilot Studio for customer-data enrichment; the Copilot Chat and Forms steps work without it |

**meeting-minutes (skill)**

https://raw.githubusercontent.com/github/awesome-copilot/main/skills/meeting-minutes/SKILL.md


## Running example: client reporting

- **Show:** work out the questions with the Discovery Partner (prompt 1), then Researcher on the sample sources (prompt 2) and Analyst on a synthetic request log (prompt 3). Pre-run Researcher; it takes longer by design.
- **Deliberately brief variant:** for the legislative change, point Researcher at what changes, which clients are affected and by when. Use the web for the public text, and flag that interpretation must come from the right specialists.
- **Other teams:** the same moves work for a process change, an internal tool or a legacy application.

## Human checkpoint

- The PM brings their own questions first and decides every add, remove and change.
- Stakeholders validate the problem.
- Check every number against its source before it goes into a problem statement.
- Web findings are context, not evidence about WTW's clients.

## Following along without the tools

- Paste sample interview notes into Copilot Chat and ask for needs, constraints and open questions.
- Use Copilot in Excel on the sample request log if Analyst isn't available.

## To build

- [ ] Build and test the Discovery Partner agent (repo-starter/m365-copilot/discovery-partner.md)
- [ ] Synthetic ad hoc request log (six months) with an effort column and a few deliberate data quality issues
- [ ] Two or three sample interview notes (non-sensitive)
- [ ] Confirm Researcher, Analyst and Facilitator are enabled for attendees
- [ ] Decide whether to show Copilot Spaces (needs a sample repository)

## Sources

**Researcher agent in Microsoft Copilot (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/manage/researcher-agent

**Get started with Analyst (Microsoft Support)**

https://support.microsoft.com/en-us/microsoft-365-copilot/get-started-with-analyst-in-microsoft-365-copilot

**Set up Facilitator in Microsoft Teams (Microsoft Learn)**

https://learn.microsoft.com/en-us/microsoftteams/facilitator-teams

**Copilot Cowork common questions (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/cowork/cowork-faq

**About GitHub Copilot Spaces (GitHub Docs)**

https://docs.github.com/en/copilot/concepts/prompting-and-context/spaces

**Copilot Notebooks is now Copilot Workspaces (Microsoft Support)**

https://support.microsoft.com/en-us/microsoft-365-copilot/copilot-notebooks-to-copilot-workspaces

**The Four Big Risks (Silicon Valley Product Group)**

https://www.svpg.com/four-big-risks/

**ChatGPT decreases idea diversity in brainstorming (Nature Human Behaviour, 2025)**

https://www.nature.com/articles/s41562-025-02173-x

**Agent entry points: @mention an agent in a conversation (Microsoft Learn)**

https://learn.microsoft.com/en-us/agents/design-guidelines/agent-entry-points
