# 00 — Meet the Tools

**Microsoft 365 Copilot · Copilot Cowork · GitHub Copilot**

**Session segment:** Introduction: the four roles and where the tools fit · **Proposed time:** 15 minutes

---

## The idea to land

**Pick the tool by where the work lives.** Product work moves through four kinds of artifact. Each tends to live in a different place, and a different tool sits closest to it.

| Artifact role | What teams call it | Where it usually lives | Tool closest to it |
|---|---|---|---|
| The ask | ADO initiative, intake form, email, meeting notes, legislative change | Outlook, Teams, meetings, Azure DevOps | Microsoft 365 Copilot for the conversation; GitHub Copilot for the backlog history |
| The definition | PRD, business case, feature brief, scope note | Word, SharePoint, OneDrive | Microsoft 365 Copilot |
| The work | Epics, features, use cases, user stories, acceptance criteria, test cases | Azure DevOps Boards, GitHub Issues, repositories | GitHub Copilot |
| The update | Pipeline reports, leadership decks, release notes, FAQs, procedures | PowerPoint, Word, email, Teams | Copilot Cowork |

> **Naming note:** Microsoft's newer pages and the Copilot app increasingly say "Microsoft Copilot", and the new Home (where Chat and Cowork come together) is still rolling out, so screens may differ from screenshots.

---

## Microsoft 365 Copilot: think and draft where the work already is

**What it is.** AI built into Microsoft 365 that works with the email, meetings, chats and files you already have permission to see, plus the web where your organization allows it. You use it in Copilot Chat and inside Word, Excel, PowerPoint, Outlook and Teams.

**Most effective for PMs and POs when** the source material is conversations and documents, and you want an answer, a summary, an analysis or a first draft that you then refine yourself.

| Capability | Product use |
|---|---|
| Copilot Chat (Work) | Find what was said and decided about a request across mail, meetings, chats and files |
| Copilot in Word | Draft the definition from the ask in your team's template; review a draft against its sources |
| Copilot in Excel and the Analyst agent | Analyse request logs, usage data and estimation sheets; Analyst calculates statistics, trends and outliers and returns a readable report |
| Copilot in PowerPoint | Build the review or stakeholder deck from the definition |
| Researcher agent | Complex, multi-step research across your work content and the web, returned as a structured report with citations |
| Facilitator (Teams meetings) | Live shared notes, decisions and open questions; creates a Word document from the meeting (generally available); PowerPoint deck creation is in preview |
| Agent Builder | A no-code agent that carries your template, examples and SharePoint or connector knowledge. Bring it into an ongoing chat with @ |
| Prompt Gallery | Save prompts that work and share them with your team |

**Not the right tool for** multi-step work that has to run across several apps and end in several files (use Cowork), or for creating and changing backlog items (use GitHub Copilot).

---

## Copilot Cowork: delegate a multi-step assignment

**What it is.** The agentic experience in Microsoft Copilot. You describe the outcome; Cowork plans and carries out the steps across Microsoft 365: research, Word, Excel, PowerPoint and PDF files, email, meetings and Teams posts. It shows each action as it works and asks for approval before sensitive actions such as sending an email or posting in Teams.

**How it differs from Copilot Chat.** Chat is for quick, single-step help (a draft, an answer, an insight) and responds in seconds to minutes. Cowork is for multi-step work across apps that ends in finished files and actions, and it can run for minutes to hours.

**Most effective for PMs and POs when** the output is a package or a routine: a release readiness pack, a review pack (deck, pre-read and invitation), a weekly pipeline update, a post-release assessment.

**Make it repeatable**

- **Custom skills.** A SKILL.md file in its own subfolder of OneDrive /Documents/Cowork/skills/ (for example /Documents/Cowork/skills/pipeline-update/SKILL.md). Up to 50 per person; Cowork picks them up at the start of each session.
- **Custom instructions.** Standing preferences (tone, formatting, scheduling rules) applied to every task. Up to 20 KB.
- **Scheduled prompts.** Ask for a schedule in plain language; manage them under Automations > Scheduled.
- **Event-driven tasks.** Run when a matching email arrives or a Teams message is posted; you choose which actions can run without asking.
- **Earlier work as context.** Point a new request at previous Chat conversations or Cowork tasks instead of restating them.

**Know the limits** (Microsoft's stated limitations)

- Works with files in OneDrive and SharePoint, not files stored on your device.
- Can't delete files or folders.
- Microsoft doesn't validate custom skills, so review what they produce.
- Attachments must be under 200 MB; encrypted files need the EXTRACT and VIEW usage rights.
- Billing is usage-based; admins manage who has access through spending policies.

**Not the right tool for** a quick answer (Chat is faster) or work inside the backlog or repository.

---

## GitHub Copilot: from the product owner's seat

**What it is.** An AI assistant across the software lifecycle: chat, agent mode in VS Code, the Copilot cloud agent (formerly Copilot coding agent), code review, Copilot CLI and Copilot Spaces. For PMs and POs the value isn't writing code. It's **working directly against the backlog** (Azure DevOps through the Azure DevOps MCP Server, or GitHub Issues) and **asking questions of the codebase** in plain language.

**Most effective for PMs and POs when** the source of truth is the backlog or the repository:

- search the backlog for duplicates, related work, past decisions and rejected requests
- plan a breakdown with the Plan agent before anything is written
- draft epics, features and stories with testable acceptance criteria, then create them after review
- trace a definition to the backlog and flag what was lost, added or changed
- explain a defect and its business impact
- start the cloud agent from an Azure Boards work item to get a draft pull request for engineers to review
- draft release notes from closed work items and merged pull requests

**Make it repeatable**

- **Repository instructions:** .github/copilot-instructions.md for team conventions such as story format and Definition of Ready.
- **Custom agents:** .github/agents/NAME.agent.md, a role with its own instructions, tools and MCP servers (for example, a read-only backlog scout).
- **Agent skills:** .github/skills/NAME/SKILL.md in the repository, or ~/.copilot/skills for personal skills; a repeatable procedure with its templates and scripts.
- **MCP servers:** the Azure DevOps MCP Server, the GitHub MCP server and others.
- **Prompt files are being phased out.** In VS Code, *.prompt.md files run only in the Local harness, which is deprecated and will be removed by February 2027. Build new reusable workflows as skills.

**Copilot Spaces** let a PO gather repositories, issues, pull requests, notes and uploaded files in one place and ask questions grounded in them. Anyone with a Copilot license, including Copilot Free, can create one.

**Not the right tool for** stakeholder communications, or research across email, meetings and Microsoft 365 files; it has no built-in access to them.

---

## Side by side

| | Microsoft 365 Copilot | Copilot Cowork | GitHub Copilot |
|---|---|---|---|
| Think of it as | A research and drafting partner in your Microsoft 365 apps | A delegate that carries out an assignment | A teammate inside the backlog and the code |
| You work by | Asking and refining, turn by turn | Describing the outcome, then approving actions | Asking, planning and approving changes to work items, documents or code |
| It can reach | Mail, meetings, chats and files you can access; the web where allowed; Copilot connectors | The same Microsoft 365 content with your permissions; Edge with your sign-ins where allowed; plugin connectors | Repositories, issues and pull requests; Azure DevOps and other systems through MCP servers |
| Typical output | Answers, analysis and drafts inside the app | Finished files plus drafted emails, posts and meetings: a package | Work items, plans, markdown documents, pull requests and reviews |
| Make it repeatable with | Shared prompts in Prompt Gallery; Agent Builder agents | Custom skills; custom instructions; scheduled and event-driven tasks | Repository instructions; custom agents; agent skills; MCP |
| Hand off when | The work needs to go into the backlog | Detailed backlog work is needed | Stakeholders need an update |

## Better together: how work moves between the tools

1. The **ask** arrives in Outlook or Teams. **Microsoft 365 Copilot** finds earlier conversations and shapes the ask into the intake fields.
2. **GitHub Copilot** with the Azure DevOps MCP Server checks the backlog for duplicates, dependencies and history.
3. **Microsoft 365 Copilot** in Word drafts the definition in the team's template, then challenges it before review.
4. **GitHub Copilot** breaks the approved definition into work items with acceptance criteria and traces them back to the definition.
5. Well-formed stories can go to the **Copilot cloud agent** from Azure Boards (GitHub repositories only).
6. **Copilot Cowork** builds the update: pipeline report, review pack, release readiness package.
7. **Microsoft 365 Copilot** (Analyst, Researcher) measures results against the success measures, which becomes the next ask.

**Keep one home for the initiative.** A Copilot Project (your own work, usable with Chat and Cowork) or a Copilot Workspace (shared with the team; formerly Copilot Notebooks) keeps an initiative's files and conversations together, so each phase starts from what already exists. Both are rolling out; check availability in your tenant.

**The bridges**

| Bridge | What it connects | Know before you rely on it |
|---|---|---|
| Azure DevOps MCP Server | GitHub Copilot in VS Code, Visual Studio, Copilot CLI and the GitHub Copilot app (also Copilot Studio) to work items, iterations, wikis, test plans and repos | Needs agent mode. The remote server needs an Azure DevOps organization backed by Microsoft Entra ID and supports a read-only mode. The local server needs Node.js 20 or later. |
| Azure DevOps Work Items Copilot connector | Microsoft 365 Copilot, and agents built in Agent Builder or Copilot Studio, to ADO work items | Deployed by an admin. Azure DevOps Services only; one organization per connection; work items only (not code, pipelines or wikis). Indexes fields such as title, description, state and tags, not comments. |
| Azure Boards to GitHub Copilot | An ADO work item to a branch and draft pull request from the cloud agent | GitHub repositories only (Azure Repos aren't supported). Shares the title, description, acceptance criteria and comments. Takes about 5 to 15 minutes. Doesn't handle dependencies between work items. |
| A copy of the definition each tool can read | The PRD to every tool | Microsoft 365 Copilot and Cowork read SharePoint and OneDrive. For GitHub Copilot, keep a markdown copy in the repository or add it to a Copilot Space. |

## The prompting pattern used throughout

Every example prompt in this course follows the same four-part pattern:

```text
SOURCE  Use [the request email / initiative #ID / the attached PRD] as the only source.
FORMAT  Follow the structure of [our template / this example].
RULES   Keep [the requester's wording, IDs, figures]. Don't invent [numbers, dates, names,
        requirements]. Mark anything missing as [OPEN QUESTION].
CHECK   Then list the gaps, assumptions and questions I should resolve before I share this.
```

A person reviews everything before it goes to the backlog or to stakeholders.

**Standardize the pattern, not the prompt.** A common worry is that everyone invents their own prompts and output quality varies. The answer is to save a proven pattern where the team can reuse it:

| Tool | Where a proven pattern lives |
|---|---|
| Microsoft 365 Copilot | A shared prompt in Prompt Gallery; an Agent Builder agent with the template as knowledge |
| Copilot Cowork | A custom skill that holds the format, rules and checks |
| GitHub Copilot | Repository instructions for conventions; a custom agent per role; an agent skill per procedure |

Cowork skills and GitHub Copilot agent skills share the same SKILL.md shape (a name and description in YAML, then instructions), so a checklist-style skill can live in both places. Steps that depend on one tool's actions won't carry over.

## Where to find more examples

Each phase doc ends with examples worth borrowing from these libraries:

| Library | Publisher | Best for |
|---|---|---|
| Awesome GitHub Copilot | GitHub community | Agents, skills and instructions for GitHub Copilot; mostly written for developers and GitHub Issues |
| Spec Kit | GitHub | A spec-driven workflow with an idea assessment, clarifying questions and a read-only consistency check |
| Azure DevOps MCP Server examples and Azure DevOps skills | Microsoft | Tested prompts and sample skills for work items, iterations and builds |
| AI Work Item Assistant | Microsoft | AI drafting, refinement and insights inside Azure Boards, without leaving Azure DevOps |
| Microsoft Scenario Library | Microsoft | Step-by-step Microsoft 365 Copilot prompt sequences by business function |

Community items come from third-party contributors, so read them, take the useful parts and adapt them to your own backlog and templates.

**Awesome GitHub Copilot**

https://awesome-copilot.github.com/

**Spec Kit documentation (GitHub)**

https://github.github.com/spec-kit/reference/agentic-sdd.html


## Access and setup checklist

- **Microsoft 365 Copilot:** a Microsoft 365 Copilot license. Check which features are enabled for you: Researcher, Analyst, Agent Builder, Facilitator and web grounding.
- **Copilot Cowork:** open Microsoft Copilot and select Cowork. Admins manage access; billing is usage-based. [VERIFY the license prerequisite for WTW: Microsoft's launch material ties Cowork to the Microsoft 365 Copilot license.]
- **GitHub Copilot:** a GitHub Copilot license; WTW colleagues without one can request a licence through Company Portal. Install VS Code with GitHub Copilot and use agent mode for MCP.
- **Azure DevOps MCP Server (remote).** Start read-only while exploring. Example configuration based on Microsoft Learn; replace {organization} with your Azure DevOps organization name:

```json
{
  "servers": {
    "azure-devops": {
      "url": "https://mcp.dev.azure.com/{organization}",
      "type": "http",
      "headers": {
        "X-MCP-Toolsets": "wit,work,wiki",
        "X-MCP-Readonly": "true"
      }
    }
  },
  "inputs": []
}
```

Remove the read-only header only when you're ready to let Copilot create or update work items, and keep approving each change. [VERIFY: VS Code is moving customizations to its Copilot harness; confirm where your version keeps MCP configuration.]

The server's tools are grouped by job: reading work items (wit_work_item, wit_backlog, wit_query, search_workitem), writing them (wit_work_item_write, wit_work_item_link_write) and comments (wit_work_item_comment_write). Read-only mode hides the write tools.

## Following along without all three tools

- The prompting pattern works in Copilot Chat with pasted sample text, so everyone can do the drafting and challenge exercises.
- Backlog exercises (Phases 1 and 5): watch the GitHub Copilot demo, then repeat the reasoning in Copilot Chat on an exported sample backlog.
- Cowork exercises (Phases 6 and 7): watch the package being built, then draft one artifact from it with Copilot in Word.

## Quick check (optional)

1. *A sponsor wants a weekly pipeline update built from the backlog and last week's email.* Cowork, as a scheduled prompt, fed by a backlog status file or export saved to SharePoint.
2. *Was a similar request rejected two years ago?* GitHub Copilot with the Azure DevOps MCP Server. Microsoft 365 Copilot can help if the ADO connector is deployed, but the connector doesn't index comments, where rejection reasons often sit.
3. *You have a one-paragraph email and need a first-draft problem statement.* Microsoft 365 Copilot Chat or Copilot in Word.

## Sources

**Copilot Cowork common questions (Microsoft Learn, updated 18 November 2026)**

https://learn.microsoft.com/en-us/copilot/cowork/cowork-faq

**Researcher agent in Microsoft Copilot (Microsoft Learn, updated 3 November 2026)**

https://learn.microsoft.com/en-us/copilot/manage/researcher-agent

**Get started with Analyst (Microsoft Support)**

https://support.microsoft.com/en-us/microsoft-365-copilot/get-started-with-analyst-in-microsoft-365-copilot

**Set up Facilitator in Microsoft Teams (Microsoft Learn)**

https://learn.microsoft.com/en-us/microsoftteams/facilitator-teams

**Agent Builder overview (Microsoft Learn, updated 27 October 2026)**

https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder

**Understand Prompt Gallery in Copilot (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/manage/copilot-prompt-gallery

**Copilot Notebooks is now Copilot Workspaces; Projects vs Workspaces (Microsoft Support)**

https://support.microsoft.com/en-us/microsoft-365-copilot/copilot-notebooks-to-copilot-workspaces

**GitHub Copilot cloud agent (GitHub Docs)**

https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent

**Adding repository custom instructions for GitHub Copilot (GitHub Docs)**

https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions

**Creating custom agents for Copilot cloud agent (GitHub Docs)**

https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-custom-agents

**Adding agent skills for GitHub Copilot (GitHub Docs)**

https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills

**About GitHub Copilot Spaces (GitHub Docs)**

https://docs.github.com/en/copilot/concepts/prompting-and-context/spaces

**Use prompt files in VS Code: Local harness deprecation (VS Code Docs)**

https://code.visualstudio.com/docs/agent-customization/prompt-files

**Set up the remote Azure DevOps MCP Server (Microsoft Learn)**

https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server?view=azure-devops

**Enable AI assistance with the Azure DevOps MCP Server (Microsoft Learn)**

https://learn.microsoft.com/en-us/azure/devops/mcp-server/mcp-server-overview?view=azure-devops

**Azure DevOps Work Items connector overview (Microsoft Learn, updated 19 March 2026)**

https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/azure-devops-work-items-overview

**Use GitHub Copilot with Azure Boards (Microsoft Learn, updated 17 June 2026)**

https://learn.microsoft.com/en-us/azure/devops/boards/github/work-item-integration-github-copilot?view=azure-devops
