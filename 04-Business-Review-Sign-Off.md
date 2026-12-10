# Phase 4 — Business Review / Sign-Off

**Artifact role:** The definition, agreed · **Session segment:** Challenge and trace (part 1: challenge) · **Primary tool:** Microsoft 365 Copilot

---

## What happens in this phase

Product reviews the PRD with the business to confirm that the right problem is being solved, the scope meets the need, important requirements aren't missing, and everyone understands what's in and out of scope.

**Output:** an agreed product direction and approved scope before detailed requirements are written.

## Where PMs and POs lose time today

- Requirements describe the happy path; exceptions surface in development or after release.
- Reviews end without a clear record of what was decided and what changed.
- Review decks and pre-reads are rebuilt by hand from the PRD.
- Prioritization and capacity decisions are argued without a shared view of the inputs.

## Tool assignment (preliminary)

| Tool | Fit | What it does in this phase | Why this tool |
|---|---|---|---|
| Microsoft 365 Copilot (Word, Chat) | ● Primary | Challenges the PRD for missing scenarios, exceptions, ambiguity, assumptions and inconsistencies, and compares it with the original ask | The definition lives in Word |
| Microsoft 365 Copilot in PowerPoint | ● Primary | Builds the review deck from the PRD | The review is a meeting with a deck |
| Facilitator (Teams) | ◐ Supporting | Tracks decisions, scope changes and parked questions in the review; creates the sign-off record as a Word document | The decision happens in the meeting |
| Copilot Cowork | ◐ Supporting | Review pack (pre-read, deck, decision log, draft invitation); after the meeting, updates the logs and drafts follow-ups | Several artifacts plus follow-through |
| GitHub Copilot + Azure DevOps MCP Server | ○ Optional | Records the approved decision on the initiative | The backlog stays the system of record |

## Example prompts

### 1. Challenge the definition
*Copilot in Word or Copilot Chat*

```text
Act as a critical reviewer of the attached PRD. Don't rewrite it.
Find and list, with the section each relates to:
- missing scenarios and exception paths: poor or missing input, system failure, no permission,
  volume spikes, an abandoned step, timing (cut-offs, time zones, holidays)
- ambiguous terms two readers could interpret differently
- assumptions stated as facts
- inconsistencies between sections
- requirements with no success measure, and success measures with no baseline
Rate each finding High, Medium or Low impact and give the question to put to the business.
```

Teaching point from the design session: a claims process can be well defined for a clean incoming document, yet say nothing about one that's poor quality or unreadable. Copilot is good at asking "what happens when…" across every branch.

### 2. Compare the definition with the original ask
*Copilot Chat*

```text
Compare the original request [file 1] with the PRD [file 2].
Table: Item | In the request | In the PRD | Status (kept / changed / dropped / added).
For anything changed, dropped or added, say whether the PRD explains why. Don't judge whether a
change is right; flag it so I can confirm it with the requester.
```

### 3. Build the review deck
*Copilot in PowerPoint*

```text
Create a seven-slide review deck from /[PRD]: the problem, who it affects, the objective and success
measures, in scope, out of scope, the decisions we need today, and open questions. Use our template's
layouts, no more than four bullets per slide, and put the detail in speaker notes.
```

### 4. Capture the decision
*Facilitator in the scheduled review meeting*

```text
@Facilitator, track every decision and scope change in this review, and any question we park.
```

```text
@Facilitator, create a Word document of the sign-off record from this meeting: decisions, scope
changes with the reason given, conditions on approval, and open questions with owners.
```

### 5. Review pack and follow-through
*Copilot Cowork*

```text
Prepare the review pack for the client reporting PRD:
1. A two-page pre-read (Word) from [PRD] that highlights the decisions needed.
2. The review deck (PowerPoint) from the same source.
3. A decision log (Excel): decision, options, recommendation, decided by (role), date, status.
4. Draft (don't send) the invitation to [sponsor and reviewers] with the pre-read attached.
After the meeting, when I share the Facilitator record, update the PRD change log and the decision
log, and draft the follow-up email for my review.
```

**Prioritization note.** If the team scores initiatives (for example with WSJF), Copilot in Excel can lay out the inputs and show how sensitive the ranking is to each estimate. The score and the call stay with the people accountable for them.

## Skills and agents to build

| Asset | Tool | Purpose |
|---|---|---|
| prd-challenger (custom skill) | Copilot Cowork or GitHub Copilot | The team's challenge checklist, including the misses it sees most often |
| review-pack (custom skill) | Copilot Cowork | Pre-read, deck and decision log in standard formats |
| "Challenge this definition" (shared prompt) | Microsoft 365 Copilot | Prompt 1 saved to Prompt Gallery and shared with the team |

**Starter: prd-challenger**, saved as /Documents/Cowork/skills/prd-challenger/SKILL.md in OneDrive, or .github/skills/prd-challenger/SKILL.md in a repository

```markdown
---
name: prd-challenger
description: Reviews a PRD, business case or feature brief for missing scenarios, exception paths, ambiguity, untested assumptions, inconsistencies and missing success measures. Use when asked to challenge, stress-test or review a requirements document.
---
# Challenge a definition
Read the whole document first. Don't rewrite it.
Check, section by section:
1. Exception paths: bad or missing input, system failure, no permission, high volume,
   abandoned step, timing (cut-offs, time zones, holidays).
2. Ambiguity: words such as "fast", "flexible", "secure", "real time" or "all" without a measure.
3. Assumptions presented as facts.
4. Conflicts between sections.
5. Every in-scope feature has a success measure; every measure has a baseline.
Output a table: Finding | Section | Impact (H/M/L) | Question for the business.
Never invent requirements. Label your own suggestions as suggestions.
```

**Templates for this phase:** repo-starter/docs/templates/ (prd-challenge-checklist.md, review-pre-read-template.md, decision-log-template.md); the Decision Log and PRD Change Log sheets in templates/Product-Lifecycle-Trackers.xlsx; repo-starter/m365-copilot/challenge-this-definition.md; prd-challenger and review-pack skills

## Examples worth borrowing

| Item | What to borrow | Change for your team |
|---|---|---|
| Devils Advocate (agent) | Raises one objection at a time and offers no solutions; when you type "end game" it sums up how well the definition held up and what is still exposed | Usable as is on the sample PRD; a good live demo for this segment |
| Doublecheck (agent) | Pulls the factual claims out of a draft, finds a source for each, and lists the likeliest errors first ("links, not verdicts") | Checks against the web only, so it suits public claims such as regulations, not internal figures |
| Spec Kit: Agentic Idea Assessment (GitHub) | The decide step: a scorecard rated strong, adequate, weak or unknown, and a verdict of go, needs clarification or stop, with the deciding reason recorded | A ready-made structure for the sign-off record. Keep the rule that weak evidence can't justify a go |
| Spec Kit: specify, clarify, checklist and analyze commands (GitHub) | checklist generates a quality checklist for the requirements themselves: are they complete, clear and testable? | Run it on the PRD before the review meeting |

**Devils Advocate (agent)**

https://awesome-copilot.github.com/agent/devils-advocate/

**Doublecheck (agent)**

https://raw.githubusercontent.com/github/awesome-copilot/main/agents/doublecheck.agent.md



## Running example: client reporting

- **Show:** prompt 1 on the sample PRD. Findings it should surface include: which time zone governs a "monthly" schedule; what happens to a schedule when a recipient leaves the client organization; what happens when a saved report behind a schedule is edited or deleted; how long generated reports are kept; and the fact that "flexible, self-service" has no measure.
- **Deliberately brief variant:** challenging the legislative request flags the unknown compliance deadline and the unknown set of affected clients.
- **Other teams:** steering committee papers, business case approvals, change requests.

## Human checkpoint

- The business signs off, with the challenge findings as input.
- Confirm every change between the ask and the PRD with the requester.
- Record decisions in the system of record (the initiative, the decision log), not only in meeting notes.

## Following along without the tools

- Everyone can run prompt 1 in Copilot Chat on the sample PRD.

## To build

- [ ] Sample PRD with a few planted gaps (missing exception paths, an unmeasured term, a measure with no baseline)
- [ ] Facilitator demo: a scheduled Teams meeting with transcription on, or a prepared example of the output
- [ ] Test prd-challenger in both Cowork and GitHub Copilot

## Sources

**Set up Facilitator in Microsoft Teams (Microsoft Learn)**

https://learn.microsoft.com/en-us/microsoftteams/facilitator-teams

**Understand Prompt Gallery in Copilot (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/manage/copilot-prompt-gallery

**Copilot Cowork common questions (Microsoft Learn)**

https://learn.microsoft.com/en-us/copilot/cowork/cowork-faq

**Adding agent skills for GitHub Copilot (GitHub Docs)**

https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills
