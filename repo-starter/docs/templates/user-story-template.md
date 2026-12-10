# User story template

*Phase 5 · The work. One story per block. The same fields map to Azure DevOps: Title, Description, Acceptance Criteria, Tags. A well-formed story can also be handed to the Copilot cloud agent, so the acceptance criteria become its instructions.*

## Title
*Action-led, from the user's point of view.*

[Role can do something]

> Example: Client can save a report configuration

## Story
*Who, what, and why.*

As a [role], I want [capability] so that [benefit].

## Source
*The PRD requirement this delivers. A story with no source is scope creep until the product owner decides otherwise.*

[PRD F2.1] · [parent feature #ID]

## Business rules
*Rules the behavior must follow, taken from the PRD or discovery.*

- [rule]

## Acceptance criteria
*3 to 5 criteria, Given / When / Then, each testable as pass or fail, including at least one error or edge case. See the acceptance-criteria skill.*

1. Given [starting state], When [action or event], Then [observable result].
2. Given [starting state], When [action or event], Then [observable result].
3. Given [error or edge condition], When [action or event], Then [observable result].

## Edge cases not covered
*Known exception paths this story doesn't handle, and where they're handled instead.*

- [edge case] · [handled by story #ID, or OPEN QUESTION]

## Dependencies and open questions
- [dependency or question] · [owner role]

## INVEST check
| Check | Pass? | Note |
|---|---|---|
| Independent: can be built and released without another story | [Y/N] | |
| Negotiable: describes the need, not a fixed design | [Y/N] | |
| Valuable: a user or the business sees a benefit | [Y/N] | |
| Estimable: the team knows enough to size it | [Y/N] | |
| Small: fits in one sprint | [Y/N] | |
| Testable: every criterion can pass or fail | [Y/N] | |

## Tags
ai-drafted (removed by a person after review)
