# AI Across the Product Lifecycle: WTW Product Training

**Working content set · Preliminary draft for review · 9 December 2026**

Built from the *Advanced Skilling Use Case: From Business Request to Product Delivery and Readiness* (the client reporting example) and the session outline shared with WTW on 7 December 2026.

---

## What this set is

Content for the two-hour session for WTW product managers, product owners and product leaders on Thursday, 10 December 2026 (9:00 AM and 1:00 PM ET deliveries). It introduces Microsoft 365 Copilot, Copilot Cowork and GitHub Copilot, then walks the product lifecycle one phase at a time. Each phase is treated as a use case with:

- a preliminary tool assignment (primary, supporting, optional)
- starter prompts that follow one reusable pattern
- skills or agents that would make the work repeatable, with a starter file
- the running example, a deliberately brief variant, and what a person must check
- examples worth borrowing from Microsoft and GitHub libraries

## Design principles

1. **Four roles, many names.** Teams name their artifacts differently, so the content is organized by the role an artifact plays:
   - **The ask:** an ADO initiative, intake form, email, meeting notes or a legislative change
   - **The definition:** a PRD, business case, feature brief or scope note
   - **The work:** epics, features, use cases, user stories, acceptance criteria and test cases
   - **The update:** pipeline reports, leadership decks, release notes, FAQs and operational procedures
2. **One team's example, not the standard.** Client reporting is the running example. Every phase also shows how the same activity applies to other artifacts and processes.
3. **Pick the tool by where the work lives.** Conversations and documents: Microsoft 365 Copilot. Backlog and repository: GitHub Copilot. Multi-artifact packages and recurring updates: Copilot Cowork.
4. **Enrich, don't recreate.** Today the same information is rebuilt for estimation, the PRD, epics, stories, tests and stakeholder material. Each phase here starts from the previous phase's output.
5. **One prompting pattern.** Every prompt follows **Source → Format → Rules → Check**. Teams reuse a proven pattern by saving it as a skill, an agent or a shared prompt.
6. **AI drafts and challenges; the PM/PO decides.** Nothing goes into the backlog or to stakeholders until a person has reviewed it.
7. **Sample data only** in demos and exercises.

## Files in this set

| File | Covers |
|---|---|
| 00-Meet-the-Tools.md | The three tools, how they differ, where each is most effective, access and setup |
| 01-Business-Request-Intake.md | Phase 1: find what already exists; shape the incoming ask |
| 02-Product-Discovery.md | Phase 2: validate the problem, needs, constraints and open questions |
| 03-Product-Requirements-Document.md | Phase 3: draft the definition in the team's own format |
| 04-Business-Review-Sign-Off.md | Phase 4: challenge the definition and record the decision |
| 05-Detailed-Requirements-User-Stories.md | Phase 5: break the definition into work and trace it back |
| 06-Development-Delivery.md | Phase 6: report progress, explain defects, hand stories to the cloud agent |
| 07-Go-to-Market-Operational-Readiness.md | Phase 7: build the readiness package |
| 08-Measure-Post-Release-Success.md | Phase 8: compare results with the success measures and recommend the next decision |

## Tool-to-phase map (preliminary)

● primary · ◐ supporting · ○ optional

| # | Phase | Artifact role | Microsoft 365 Copilot | Copilot Cowork | GitHub Copilot |
|---|---|---|---|---|---|
| 1 | Business Request / Intake | The ask | ◐ Find earlier conversations; map the request to intake fields | ○ Triage new request emails | ● Search the backlog for duplicates, history and rejected requests |
| 2 | Product Discovery | The ask → the definition | ● Researcher, Analyst, Facilitator | ◐ Build the discovery pack | ○ Ask the codebase about constraints |
| 3 | Product Requirements Document | The definition | ● Draft in Word from the team's template | ○ PRD, summary and review deck as one package | ◐ PRD as markdown beside the backlog |
| 4 | Business Review / Sign-Off | The definition, agreed | ● Challenge the PRD; review deck; Facilitator decision record | ◐ Review pack and follow-ups | ○ Record the decision on the initiative |
| 5 | Detailed Requirements / User Stories | The work | ◐ Business read-back of the stories | ○ Trace summary to business owners | ● Draft work items with acceptance criteria; trace to the PRD |
| 6 | Development & Delivery | The work, delivered | ◐ Meeting and status summaries | ◐ Scheduled pipeline update | ● Status from the backlog; defect explanations; cloud agent from Azure Boards |
| 7 | Go-to-Market & Operational Readiness | The update | ◐ Polish individual artifacts | ● Build the readiness package | ◐ Release notes from completed work |
| 8 | Measure Post-Release Success | The update → the next ask | ● Analyst on usage data; Researcher on feedback | ◐ Assessment and 30/60/90-day check-ins | ◐ Defect and feedback trends; draft follow-up items |

**What the map shows.** The primary tool follows the artifact. GitHub Copilot opens the lifecycle (check the backlog's history before starting anything new) and leads wherever the work lives in the backlog (Phases 5 and 6). Microsoft 365 Copilot leads where the ask and the definition live in conversations and documents (Phases 2 to 4) and where results are analysed (Phase 8). Cowork leads where the output is a package (Phase 7) and supports every recurring update.

## Session flow mapping (proposed timing)

| Agreed session segment | Phases used | Proposed minutes |
|---|---|---|
| Introduction: the four roles and where the tools fit | 00 | 15 |
| Find what already exists | 1 | 10 |
| Shape the ask into a clear definition | 2, 3 | 20 |
| Break it down into work | 5 | 20 |
| Break | | 5 |
| Challenge and trace | 4, 5 | 15 |
| Communicate | 6, 7 | 15 |
| Measure post-release success | 8 | 10 |
| Close: map your own ask, definition, work and update | | 10 |
| **Total** | | **120** |

Phase 6 has no segment of its own. Its pipeline update is shown under Communicate; the defect explanation and the Azure Boards hand-off to the cloud agent are optional demos if time allows.

## Templates and starter files

| Folder | What's in it |
|---|---|
| templates/ | Word and Excel templates: PRD-Template.docx, Discovery-Findings-Template.docx, and Product-Lifecycle-Trackers.xlsx (question log, decision log, PRD change log, success measures, readiness checklist) |
| repo-starter/ | The demo repository the prompts assume: docs/templates/ (23 markdown templates with an index), docs/prd/, docs/backlog-drafts/, status/, release/, .github/ (repository instructions, four custom agents, four agent skills) and .vscode/mcp.json |
| repo-starter/cowork-skills/ | Eight Cowork skill starters to upload to OneDrive /Documents/Cowork/skills/<name>/SKILL.md |
| repo-starter/m365-copilot/ | Instructions for the Intake Coach and PRD Coach agents and the "Challenge this definition" shared prompt |

Start with repo-starter/README.md; it has a five-step setup for class.

## Build status

- [x] Tool introduction drafted (00)
- [x] Phases 1–8 drafted with preliminary tool assignments, starter prompts and skill or agent starters
- [x] Templates and repository starter built (Word, Excel and markdown)
- [ ] Create non-sensitive sample artifacts: the client reporting request email; a deliberately brief request; a small backlog with a near-duplicate, a previously rejected request and a dependency; a PRD template; a usage and feedback dataset for Phase 8
- [ ] Build and test the starter skills and agents named in each phase
- [x] Demo Azure DevOps project running (Agile process) with a seeded client reporting backlog: requests, stories, bugs and closed items
- [ ] Connect the Azure DevOps MCP Server (read-only) to the demo project and run the Phase 1 search
- [ ] Pre-run the longer Cowork tasks so finished outputs are ready to show; dry-run every demo and record a fallback
- [ ] Clear the items below

## Verify before delivery

- Which Microsoft 365 Copilot features WTW has enabled: Researcher, Analyst, Agent Builder, Facilitator and web grounding.
- Whether Copilot Projects and Copilot Workspaces (formerly Copilot Notebooks) are available in WTW's tenant; both are still rolling out.
- Cowork access for attendees (admins control it through spending policies) and the license prerequisite.
- Whether WTW's Azure DevOps organization is backed by Microsoft Entra ID, which the remote Azure DevOps MCP Server requires.
- Whether the Azure DevOps Work Items Copilot connector is deployed, which would let Microsoft 365 Copilot search work items.
- Whether the target code is in GitHub repositories, which the Azure Boards hand-off to the cloud agent requires (Azure Repos aren't supported).
- WTW's Azure DevOps process template and field names (User Story or Product Backlog Item; the Acceptance Criteria field).
