# Product lifecycle repository starter

The demo repository the course assumes: repository instructions, custom agents and agent skills for GitHub Copilot; a read-only Azure DevOps MCP configuration; one template per lifecycle artifact; the working folders the prompts write to; and the Copilot Cowork and Microsoft 365 Copilot starters from the phase docs.

It holds no client data. The working folders start empty; prompts and agents fill them during class.

## Folder map

| Path | What it holds | Phase |
|---|---|---|
| .github/copilot-instructions.md | Story format, Definition of Ready, where PRDs and drafts live, terminology, approval rules | All (GitHub Copilot) |
| .github/agents/backlog-scout.agent.md | Read-only search for duplicates, related work, rejected requests and decisions | 1 |
| .github/agents/ado-story-writer.agent.md | Definition → epics, features and stories; previews every change; writes only after approval | 5 |
| .github/agents/trace-checker.agent.md | Read-only request → PRD → backlog trace: lost, added, changed, with severity | 5 |
| .github/agents/delivery-status.agent.md | Read-only epic or iteration status, written to status/ | 6 |
| .github/skills/acceptance-criteria/ | Testability rules with good and bad examples | 5 |
| .github/skills/prd-challenger/ | Challenge checklist for a definition (same file as the Cowork skill) | 4 |
| .github/skills/defect-explainer/ | Business-impact explanation of a bug | 6 |
| .github/skills/release-notes/ | Release notes from closed items and merged pull requests | 7 |
| .vscode/mcp.json | Remote Azure DevOps MCP server, read-only | All |
| docs/templates/ | One template per artifact, with an index (docs/templates/README.md) | 1–8 |
| docs/prd/ | Definitions in markdown, for example client-reporting.md | 3, 5 |
| docs/backlog-drafts/ | Proposed backlog changes and trace reports for review | 5 |
| status/ | Delivery status files | 6 |
| release/ | Release notes | 7 |
| cowork-skills/ | Copilot Cowork SKILL.md starters to upload to OneDrive | 1–8 |
| m365-copilot/ | Agent Builder instructions and a shared prompt | 1, 2, 3, 4 |

## Use it in class

1. **Create the repository.** Copy the contents of this folder to the root of a GitHub repository (or a local folder) and open it in VS Code with GitHub Copilot signed in.
2. **Connect Azure DevOps read-only.** In .vscode/mcp.json, replace {organization} with your Azure DevOps organization name, start the azure-devops server and sign in with your Microsoft Entra ID account. Keep "X-MCP-Readonly": "true" while exploring.
3. **Check Copilot sees the setup.** Open Copilot Chat in agent mode. Confirm the agents list shows backlog-scout, ado-story-writer, trace-checker and delivery-status, and that the tools list includes the azure-devops read tools (wit_work_item, wit_backlog, wit_query, search_workitem; check the names in your server's list).
4. **Add the definition.** Copy docs/templates/prd-template.md to docs/prd/<initiative>.md and fill it in, or ask Copilot to draft it from the Azure DevOps initiative (Phase 3 prompt 3). Then run the Phase 5 prompts: the backlog draft lands in docs/backlog-drafts/ for review.
5. **Set up the other tools.** Upload each cowork-skills/<name>/SKILL.md to OneDrive at /Documents/Cowork/skills/<name>/SKILL.md, and paste the m365-copilot/ starters into Agent Builder or Prompt Gallery.

**Writing to Azure DevOps.** Only after the product owner has approved a backlog draft: remove the "X-MCP-Readonly" header (or add a second, write-enabled server entry), restart the server, and approve each tool call when VS Code asks. Put the read-only setting back afterwards.

## Adapting it

- Replace the templates with your team's own; the prompts, agents and skills refer to them by path.
- Change the work item type names in .github/copilot-instructions.md to match your process (User Story, Product Backlog Item or Issue).
- Keep .github/copilot-instructions.md and docs/templates/definition-of-ready-and-done.md in step.
