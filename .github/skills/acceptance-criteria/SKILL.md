---
name: acceptance-criteria
description: Writes and reviews testable acceptance criteria for user stories, product backlog items and use cases. Use when drafting stories, reviewing a backlog draft, or when asked whether acceptance criteria are testable.
---
# Acceptance criteria

## Rules
1. Write each criterion as Given / When / Then, one behavior per criterion.
   Given is the starting state; When is one action or event; Then is a result someone can observe.
2. Testable means a tester can mark it pass or fail without asking the author.
   Use states, roles, messages, counts and limits.
3. No subjective words without a measure: fast, quick, easy, intuitive, user-friendly, flexible,
   seamless, secure, robust, real time, all, appropriate, etc.
4. Write 3 to 5 criteria per story, including at least one error or edge case: no permission,
   missing or bad input, system failure, timeout, empty result, repeated action, cut-off or time zone.
5. Describe behavior, not implementation: no table names, frameworks or screen layouts.
6. Every criterion tests the requirement the story is linked to. Limits (time, size, retention)
   come from the PRD's constraints. If the PRD has no figure, write [OPEN QUESTION]; never invent one.

## Bad and good
| Bad | Why it fails | Testable version |
|---|---|---|
| Reports generate quickly. | No measure | Given a client requests a standard monthly report, When generation completes, Then the report is available within [N seconds, from PRD constraints, or OPEN QUESTION]. |
| Users can schedule reports easily. | Subjective; no behavior | Given a client has a saved report, When they set it to run monthly on day 1, Then the schedule shows the next run date in [time zone: OPEN QUESTION]. |
| The system handles errors. | Which error? What result? | Given a scheduled report fails to generate, When the run ends, Then the schedule owner is notified with the report name and run date, and the next scheduled run is unaffected. |
| Only authorized users can see reports. | "Authorized" is undefined | Given a user without reporting access for client A, When they open a saved report link for client A, Then access is denied and no report data is shown. |
| Supports all export formats. | "All" is unbounded | Given a completed report, When the client chooses Download, Then the formats offered are [formats listed in the PRD]. |
| The page uses an async job queue. | Implementation, not behavior | Given a client submits a report request, When they leave the page before generation completes, Then the request still completes and appears in their report history with its status. |

## When reviewing
Return a table: Story | Criterion | Problem (subjective / untestable / implementation / missing error case /
depends on open question / doesn't test the linked requirement) | Suggested rewrite.
Label every rewrite "suggested". Don't add scope; list possible additions under "Suggested: needs PO decision".
