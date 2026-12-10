---
name: release-readiness
description: |
  Builds a go-to-market and operational readiness package (client deck, release email, operations process, talking points and FAQ, job aid, support article) from a PRD and release notes. Use when preparing a product release or launch, for example "build the release readiness package", "make a launch kit", "prepare for the <product> release", "put together a go-to-market pack" or "get support and sales ready for the launch". Do NOT use for ongoing weekly or monthly status updates (use pipeline-update) or for writing the PRD or the release notes themselves.
metadata:
  category: productivity
  icon: Rocket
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

## When to Use
- The user is preparing a product release or launch and needs the readiness package: "release readiness package", "launch kit", "prepare for the <product> release", "go-to-market pack".
- The user has (or can point to) a PRD and/or release notes and wants client, operations, support and sales materials built from them.

## When NOT to Use
- Ongoing weekly or monthly status updates: use the pipeline-update skill.
- Writing the PRD or the release notes themselves: this skill consumes them, it does not author them.
- A single standalone document with no release context (for example a generic deck or email): handle it directly.

## Workflow
1. **Identify the product and release.** Confirm the product name, version or release name, and target date. If it is ambiguous, ask one focused question.
2. **Locate the sources.** Check attachments and the `input/` folder first, then search OneDrive/SharePoint (SearchDrive / SearchM365) for the PRD and the release notes; read them with ReadFileContent.
3. **Build a fact sheet.** List every shipped fact (feature, scope, availability date, regions, pricing, limits, dependencies) with ONE canonical wording each. Take facts from the release notes; use the PRD only for context. Mark anything unverified with [CONFIRM] and anything planned but not shipped as "not in this release".
4. **Produce each deliverable from the fact sheet**, reusing the canonical wording verbatim: client deck, client release email (draft), operations process (responsibilities, exceptions, escalation), talking points and FAQ, job aid, support knowledge article.
5. **Check consistency and gather open questions.** Build the consistency table (Fact | Where it appears | Consistent?) across all deliverables, fix any drift, then list the open questions per audience: clients, operations, support, sales.

## Output Format
| Deliverable | Format | Suggested file name |
|---|---|---|
| Client deck | PowerPoint (.pptx) | `<Product>-<Release>-Client-Deck.pptx` |
| Client release email | Outlook draft (CreateDraftMessage) — never sent | Subject: `<Product> <Release> is now available` |
| Operations process | Word (.docx) | `<Product>-<Release>-Operations-Process.docx` |
| Talking points & FAQ | Word (.docx) | `<Product>-<Release>-Talking-Points-FAQ.docx` |
| Job aid | Word (.docx) | `<Product>-<Release>-Job-Aid.docx` |
| Support knowledge article | Word (.docx) | `<Product>-<Release>-Support-KB.docx` |
| Consistency table + open questions | In the reply, or a summary doc | `<Product>-<Release>-Readiness-Summary.docx` |

If the user prefers, combine the operations process, talking points & FAQ, job aid and support article into one Word document with a section each (`<Product>-<Release>-Readiness-Pack.docx`).

## Guardrails
- **One fact, one wording:** every deliverable uses the fact sheet's canonical phrasing; no paraphrasing of shipped facts.
- **Never describe unreleased features as available.** Planned-but-not-shipped items are omitted or labelled "not in this release".
- **[CONFIRM] markers:** any fact that is unverified, conflicting or missing a source is marked [CONFIRM] and listed in the open questions.
- **Draft emails only:** create the release email as an Outlook draft; never send it.
- **Release notes missing:** do not proceed as if the PRD shipped. Ask the user for the release notes; if they want to continue anyway, mark every PRD-derived fact [CONFIRM].
- **PRD missing:** proceed from the release notes alone and note the missing PRD in the summary.
- **Conflicts between sources:** the release notes win; list each conflict (PRD said X, release notes say Y) in the open questions.
