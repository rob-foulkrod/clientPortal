# Phase 7 — Go-to-Market & Operational Readiness

**Artifact role:** The update · **Session segment:** Communicate · **Primary tool:** Copilot Cowork

---

## What happens in this phase

As the capability approaches release, Product and partner teams create the materials clients and internal teams need to understand, communicate, support and operate the change.

**Output:** a concise readiness package for rollout and adoption:

- client presentation (PowerPoint) and release communication
- operations process document, including responsibilities, exceptions and escalation paths
- Client Service and Sales talking points and FAQ
- training or a job aid for creating, saving and scheduling reports
- support knowledge article and release notes

## Where PMs and POs lose time today

- Five or six artifacts written separately from the same material, which then drift apart.
- Release content written from memory of the plan instead of what actually shipped.
- Separate review cycles with Operations, Client Service and Support.

## Tool assignment (preliminary)

| Tool | Fit | What it does in this phase | Why this tool |
|---|---|---|---|
| Copilot Cowork | ● Primary | Builds the whole package in one assignment from the PRD, release notes and delivered stories; keeps the facts consistent; drafts emails for approval | Multi-artifact, multi-app work |
| GitHub Copilot + Azure DevOps MCP Server | ◐ Supporting | Drafts release notes from closed work items and merged pull requests: the record of what actually shipped | Delivery facts live in Azure DevOps and GitHub |
| Microsoft 365 Copilot (Word, PowerPoint) | ◐ Supporting | Polishes individual artifacts and adapts them for each audience | Single-document refinement |

## Example prompts

### 1. What actually shipped
*GitHub Copilot, agent mode, Azure DevOps MCP Server*

```text
List the work items closed under Epic [#ID] since [date] and the merged pull requests linked to them.
Draft release notes in two sections: "For clients" (capabilities, in plain language) and "For internal
teams" (behavior changes, known limitations, configuration). Include only items that are closed and
merged; list anything still open under "Not in this release". Save to release/client-reporting-notes.md.
```

### 2. Build the readiness package
*Copilot Cowork*

```text
Build the release readiness package for client reporting.
Use only these sources: [PRD], [release notes], [delivered user stories export], [Operations notes].
Create:
1. A client presentation (PowerPoint, eight slides) and a client release email (draft only).
2. An operations process document (Word): responsibilities, exception handling, escalation paths.
3. Client Service and Sales talking points, plus an FAQ (Word).
4. A one-page job aid: how to create, save and schedule a report.
5. A support knowledge article.
Rules: describe only what's in the release notes; list "Not in this release" items the same way
everywhere; no dates or commitments that aren't in the sources; flag every fact that needs confirming.
Finish with a consistency check across all five outputs and the open questions for each audience.
Use my release-readiness skill. Save everything to [SharePoint folder]. Don't send anything.
```

### 3. Adapt for an audience
*Copilot in Word*

```text
Rewrite this FAQ for the Client Service team: shorter answers; add what to say when a client asks
for a report outside the standard options, and when to escalate. Keep every fact unchanged.
```

## Skills and agents to build

| Asset | Tool | Purpose |
|---|---|---|
| release-readiness (custom skill) | Copilot Cowork | The package list, formats, consistency check and "Not in this release" handling |
| release-notes (agent skill) | GitHub Copilot | Release notes from closed items and merged pull requests, with client and internal sections |

**Starter: release-readiness**, saved in OneDrive as /Documents/Cowork/skills/release-readiness/SKILL.md

```markdown
---
name: release-readiness
description: Builds a go-to-market and operational readiness package (client deck, release email, operations process, talking points and FAQ, job aid, support article) from a PRD and release notes. Use when preparing a product release or launch.
---
# Release readiness package
Source of truth: the release notes (what shipped) override the PRD (what was planned).
Produce: client deck; client release email (draft); operations process (responsibilities,
exceptions, escalation); talking points and FAQ; job aid; support knowledge article.
Rules:
- One fact, one wording: reuse the same phrasing across every document.
- Never describe unreleased features as available.
- Mark facts that need confirmation with [CONFIRM].
- Draft emails only.
Finish with a consistency table (Fact | Where it appears | Consistent?) and the open questions for
each audience.
```

**Templates for this phase:** repo-starter/docs/templates/ (release-notes-template.md, client-presentation-outline.md, release-email-template.md, operations-process-template.md, client-faq-and-talking-points.md, job-aid-template.md, support-kb-article-template.md); the Readiness Checklist sheet in templates/Product-Lifecycle-Trackers.xlsx; repo-starter/cowork-skills/release-readiness/SKILL.md

## Examples worth borrowing

| Item | What to borrow | Change for your team |
|---|---|---|
| roundup (plugin) | One set of facts written differently for each audience (leadership, client service, support) | Same caveat as Phase 6; Cowork remains the primary tool for the full package |
| Doublecheck (agent) | A claim-by-claim source check before client material goes out | Web sources only; check internal facts against the release notes |
| release-notes-showcase (plugin) | A panel in the GitHub Copilot app for composing release notes | Release notes only, and tied to GitHub activity |
| Scenario Library: Product launch (Microsoft Adoption) | Microsoft's launch sequence: positioning document in Word, leadership deck in PowerPoint, meeting actions in Teams, stakeholder email and press release | Written for marketing; the order maps onto the readiness package |
| Scenario Library: Onboard and train new users (Microsoft Adoption) | Sample prompts for a sign-off request email, a compliance task list, an end-user FAQ and a training collection | Swap the product name for the feature being released |

**roundup (plugin)**

https://awesome-copilot.github.com/plugin/roundup/

**Doublecheck (agent)**

https://raw.githubusercontent.com/github/awesome-copilot/main/agents/doublecheck.agent.md

**release-notes-showcase (plugin)**

https://awesome-copilot.github.com/plugin/release-notes-showcase/



## Running example: client reporting

- **Show:** the five artifacts listed in the use case, built by Cowork from the sample PRD and release notes. Pre-run the full package and do a short live run of one artifact. Point at how "Not in this release" stays consistent across all of them.
- **Other teams:** the same package logic applies to pipeline reports, leadership decks and operational procedures; it's the update role in any form.

## Human checkpoint

- The PO reviews every client-facing claim, with Legal, Compliance and Client Service leads where needed.
- Nothing is sent without approval.
- Check every number and date against the release notes.

## Following along without the tools

- Use Copilot in Word to draft one artifact (the FAQ or the job aid) from the sample release notes.

## To build

- [ ] Sample release notes and a delivered stories export
- [ ] Build and test the release-readiness skill
- [ ] Pre-run the full package before the session

## Sources

**Copilot Cowork common questions: built-in skills, approvals and editing Office files (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/cowork/cowork-faq

**Adding agent skills for GitHub Copilot (GitHub Docs)**

https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills

**Enable AI assistance with the Azure DevOps MCP Server (Microsoft Learn)**

https://learn.microsoft.com/en-us/azure/devops/mcp-server/mcp-server-overview?view=azure-devops
