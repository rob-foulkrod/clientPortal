---
name: defect-explainer
description: Explains a bug or production defect for a product owner in business terms - what users experience, who is affected, the likely cause with a confidence level, and the options to fix or work around it. Use when asked to explain a defect, assess its impact, or brief stakeholders about a bug.
---
# Defect explainer
Inputs: the bug work item (read with the Azure DevOps MCP server), its comments and linked items, and the code it refers to.

Write the explanation in the structure of docs/templates/defect-explainer-template.md:
1. What the user experiences, in plain language.
2. Who is affected: clients, report types or user roles, and how many, if recorded.
3. Likely cause, with a confidence level (High / Medium / Low) and the evidence for it: files, lines, work items.
4. Options to fix or work around it, each with the client impact and the risk.
5. Business impact: client, operational, financial or compliance exposure. Write "not recorded" where nothing is known.
6. What an engineer should confirm before anyone acts on this.

Rules:
- Read only. Never change code, work items or their state.
- Cite the work item IDs and file paths you used. Never invent volumes, clients or dates.
- Keep technical terms out of sections 1, 2 and 5.
