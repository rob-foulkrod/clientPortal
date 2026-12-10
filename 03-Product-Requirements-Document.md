# Phase 3 — Product Requirements Document

**Artifact role:** The definition · **Session segment:** Shape the ask into a clear definition (part 2) · **Primary tool:** Microsoft 365 Copilot in Word

---

## What happens in this phase

Product turns the validated need and the discovery findings into a PRD. The PRD sets out the objective, feature-level scope, what's out of scope, assumptions, dependencies, constraints and success measures, without trying to document every development requirement.

**Output:** a structured PRD that defines the intended product outcome and its boundaries.

> Other teams call this a business case, feature brief or scope note. Use your own template; the activity is the same.

## Where PMs and POs lose time today

- Starting from a blank document and rebuilding context that already exists in the intake and discovery outputs.
- Scope boundaries stay implicit until the review meeting.
- Success measures are added at the end, or not at all, which makes Phase 8 impossible.

## Tool assignment (preliminary)

| Tool | Fit | What it does in this phase | Why this tool |
|---|---|---|---|
| Microsoft 365 Copilot in Word | ● Primary | Drafts the PRD from the intake and discovery files in the team's template and flags gaps | The definition is a Word document for business readers |
| Microsoft 365 Copilot Chat | ◐ Supporting | Tightens scope wording; checks every success measure has a baseline | Fast, focused edits |
| GitHub Copilot | ◐ Supporting | Keeps a markdown copy of the PRD beside the backlog so Phase 5 can break it down and trace it; can draft from the ADO initiative | Teams that work in the repository keep definitions there |
| Copilot Cowork | ○ Optional | Produces the PRD, a one-page summary and a review deck as one package | Several consistent artifacts |

## Example prompts

### 1. Draft the PRD in the team's template
*Copilot in Word*

```text
SOURCE  Use /[Intake summary] and /[Discovery findings] as the only sources.
FORMAT  Follow the structure of /[Team PRD template]: Objective; Problem; Users; In scope (feature
        level); Out of scope; Assumptions; Dependencies; Constraints; Success measures; Open questions.
RULES   Keep features at feature level, with no user stories yet. Keep the requester's wording for the
        problem. Don't invent numbers, dates or commitments; mark gaps as [OPEN QUESTION].
        Every success measure needs a baseline source or [BASELINE NEEDED].
CHECK   After the draft, add a short "Gaps and inconsistencies" section: missing information,
        statements that conflict between sources, and anything in scope that discovery didn't support.
```

### 2. Make the scope boundary explicit
*Copilot Chat*

```text
Here is the In scope and Out of scope section of my PRD: [paste].
For each in-scope feature, list what a reader could reasonably assume is included but isn't stated.
Suggest wording that makes each boundary explicit. Label every suggestion "supported by the sources"
or "my suggestion", and don't add scope.
```

### 3. Draft from the ADO initiative into the repository (optional)
*GitHub Copilot, agent mode, Azure DevOps MCP Server*

```text
Read initiative [#ID] and its child items with the Azure DevOps MCP Server.
Draft docs/prd/client-reporting.md using the structure in docs/templates/prd-template.md.
Quote the initiative's problem statement exactly, and reference the work item each requirement came
from. Don't invent scope. List open questions at the end. Don't change any work items.
```

### 4. Package the PRD for review (optional)
*Copilot Cowork*

```text
Using my prd-drafter skill, turn [PRD draft] into a one-page executive summary (Word) and a
six-slide review deck (PowerPoint): problem, objective, scope in and out, success measures, open
decisions. Keep the wording consistent with the PRD and don't add scope. Save both next to the PRD.
```

## Skills and agents to build

| Asset | Tool | Purpose |
|---|---|---|
| PRD Coach (Agent Builder agent) | Microsoft 365 Copilot | Knowledge: the team's PRD template and two good PRDs on SharePoint. Instructions: Source → Format → Rules → Check |
| prd-drafter (custom skill) | Copilot Cowork | The same rules, producing the PRD, a summary and a review deck |
| Repository instructions | GitHub Copilot | Where PRDs live (docs/prd/), the template, terminology |

**Starter: PRD Coach instructions** (paste into the agent's Instructions in Agent Builder)

```text
You help product owners turn an intake request and discovery notes into a first-draft PRD in our
template.
Always:
- Use only the files the user provides or points to.
- Follow the PRD template in your knowledge sources; keep features at feature level.
- Mark missing information as [OPEN QUESTION]; never invent numbers, dates, client names or
  commitments.
- Give every success measure a baseline source or mark it [BASELINE NEEDED].
- End every draft with "Gaps and inconsistencies".
If the user asks for user stories, explain that stories come after business sign-off.
```

**Templates for this phase:** templates/PRD-Template.docx; repo-starter/docs/templates/prd-template.md; repo-starter/m365-copilot/prd-coach.md; repo-starter/cowork-skills/prd-drafter/SKILL.md; the Success Measures sheet in templates/Product-Lifecycle-Trackers.xlsx

## Examples worth borrowing

| Item | What to borrow | Change for your team |
|---|---|---|
| prd (skill) | A side-by-side of vague and measurable requirements, a rule to ask at least two questions before drafting, and a rule to mark unknowns TBD instead of inventing them | Remove the AI-system section and its sample numbers; swap in your own template |
| Create PRD Chat Mode (agent) | Asks 3 to 5 questions first, gives every story an ID, checks that each story is testable, and creates issues only after you confirm | Skip the codebase-analysis step; use work item IDs instead of its GH-001 numbering |
| project-planning (plugin) | A chain where each step builds on the last: epic PRD, feature PRD, architecture, implementation plan, issues | Its prompts don't forbid invented details; add your Rules and Check lines before using them |
| Spec Kit: specify, clarify, checklist and analyze commands (GitHub) | specify keeps the document to the what and the why, not the technology. clarify asks up to five targeted questions about weak areas and writes the answers back into the document | Built for specs in a repository; the clarify loop works as a prompt in Word or Copilot Chat |

**prd (skill)**

https://raw.githubusercontent.com/github/awesome-copilot/main/skills/prd/SKILL.md

**Create PRD Chat Mode (agent)**

https://awesome-copilot.github.com/agent/prd/

**project-planning (plugin)**

https://awesome-copilot.github.com/plugin/project-planning/

**Spec Kit: specify, clarify, checklist and analyze commands (GitHub)**

https://github.github.com/spec-kit/reference/agentic-sdd.html

## Running example: client reporting

- **Show:** prompt 1 producing the objective, the four in-scope features (customizable reporting; saved and scheduled reporting; asynchronous generation, delivery and status tracking; secure access to reporting data and existing standard reports) and the three out-of-scope items from the use case. Then point at the "Gaps and inconsistencies" section, for example a success measure with no baseline.
- **Deliberately brief variant:** run prompt 1 on the legislative request alone. The PRD skeleton comes back mostly [OPEN QUESTION], which shows why discovery comes first.

## Human checkpoint

- The PO owns scope: what's in and what's out.
- PRD wording often reappears in client material later, so get it right here.

## Following along without the tools

- Paste the sample intake and discovery notes into Copilot Chat with prompt 1 and a pasted template outline.

## To build

- [x] PRD template (Word, plus a markdown copy at docs/templates/prd-template.md)
- [ ] Sample intake summary and discovery findings to feed the draft
- [ ] Build and test the PRD Coach agent
- [ ] Decide whether to show the repository path (prompt 3) or keep it as a talking point

## Sources

**Agent Builder overview (Microsoft Learn)**

https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder

**Understand Prompt Gallery in Copilot (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/manage/copilot-prompt-gallery

**Adding repository custom instructions for GitHub Copilot (GitHub Docs)**

https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions

**Copilot Cowork common questions (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/cowork/cowork-faq
