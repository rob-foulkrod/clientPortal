# Definition challenge checklist

*Phase 4 · Run before the business review on a PRD, business case or feature brief. The prd-challenger skill uses the same checks. Challenge, don't rewrite.*

Document: [name, version] · Reviewed by: [role] · Date: [date]

## 1. Exception paths
*Requirements usually describe the clean case. Ask "what happens when…" for each feature.*

- [ ] Bad, missing or poor-quality input
- [ ] System failure or timeout part-way through
- [ ] User without permission, or whose access changes
- [ ] Volume spikes (month-end, year-end, large clients)
- [ ] Abandoned or repeated step (user leaves, double-submits)
- [ ] Timing: cut-offs, time zones, holidays
- [ ] Changes to things a feature depends on (an edited or deleted item, a departed user)

## 2. Ambiguity
- [ ] No unmeasured words: fast, flexible, self-service, secure, real time, all, easy
- [ ] Terms that two readers could interpret differently are defined

## 3. Assumptions
- [ ] Nothing presented as fact without a source
- [ ] Each assumption has a way to check it and an owner

## 4. Consistency
- [ ] Sections don't contradict each other (scope versus constraints versus measures)
- [ ] The definition still matches the original request, or every change is explained

## 5. Measures
- [ ] Every in-scope feature links to a success measure
- [ ] Every measure has a baseline, a target and a data source

## 6. Ready for review
- [ ] Out of scope is explicit
- [ ] Open questions have owners
- [ ] Decisions needed from reviewers are listed

## Findings
*Rate impact High, Medium or Low. Label your own suggestions as suggestions; never add requirements.*

| Finding | Section | Impact (H/M/L) | Question for the business |
|---|---|---|---|
| [finding] | [section] | [H/M/L] | [question] |

> Example: A "monthly" schedule doesn't say which time zone governs | F2 Saved and scheduled reporting | H | Which time zone should a client's monthly schedule follow?

## Request versus definition
| Item | In the request | In the PRD | Status (kept / changed / dropped / added) |
|---|---|---|---|
| [item] | [wording] | [wording] | [status] |
