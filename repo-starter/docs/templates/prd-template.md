# [Initiative name]: product requirements

*Phase 3 · The definition. Use for a PRD, business case, feature brief or scope note. Copy to docs/prd/<initiative>.md. Keep scope at feature level; user stories come after sign-off.*

Mark missing information [OPEN QUESTION] and never invent numbers, dates, client names or commitments. Give each requirement an ID (F1.1, F1.2…) and a source so Phase 5 can trace it.

| Field | Entry |
|---|---|
| Owner | [Product owner] |
| Status | [Draft / In review / Approved / Superseded] |
| Version and date | [0.1] · [date] |
| Request | [initiative #ID or intake summary] |
| Sources | [intake summary, discovery findings, research report, data analysis] |
| Approvers | [roles] |

## 1. Objective
*One or two sentences: the outcome the business wants, not the solution.*

[objective]

## 2. Problem
*The problem in the requester's words, then the evidence that sizes it. Every number cites a source.*

[problem statement]

- [evidence] · [source]

## 3. Users
*Who is affected, what they need, and roughly how many.*

| User or role | Need | How many | Source |
|---|---|---|---|
| [role] | [need] | [count, or OPEN QUESTION] | [source] |

## 4. In scope (feature level)
*Each feature: what it enables, for whom, and where the need came from. No user stories or design.*

### F1. [Feature name]
*What a user will be able to do, and why it matters.*

[description]

| ID | Requirement | Source |
|---|---|---|
| F1.1 | [requirement] | [work item #ID / discovery finding / intake field] |

> Example: F2. Saved and scheduled reporting: clients save a report configuration and have it run on a schedule. Source: discovery interview 2; initiative #[ID].

### F2. [Feature name]
[description]

| ID | Requirement | Source |
|---|---|---|
| F2.1 | [requirement] | [source] |

## 5. Out of scope
*What a reader could reasonably assume is included but isn't. State it explicitly, with the reason.*

| Item | Reason | Revisit when |
|---|---|---|
| [item] | [reason] | [condition or phase, or "not planned"] |

## 6. Assumptions
*Things treated as true without proof. Each needs a way to check it.*

| Assumption | How we'll check it | Owner (role) |
|---|---|---|
| [assumption] | [check] | [role] |

## 7. Dependencies
*Teams, systems, data, vendors or decisions this relies on.*

| Dependency | Needed for | Owner (role) | Status |
|---|---|---|---|
| [dependency] | [feature ID] | [role] | [status] |

## 8. Constraints
*Non-negotiable limits: performance, data retention, privacy, security, regulation, budget, deadline.*

| Constraint | Applies to | Source |
|---|---|---|
| [constraint, with a figure where one exists] | [feature ID or all] | [source] |

## 9. Success measures
*How we'll know the objective was met. Every measure needs a baseline, a target and a data source; copy them into the success-measure tracker.*

| Measure | Baseline | Target | Source of data | Measured when |
|---|---|---|---|---|
| [measure] | [value and date, or BASELINE NEEDED] | [value, or OPEN QUESTION] | [system, report or log] | [30 / 60 / 90 days after release] |

## 10. Open questions
*Anything that must be answered before or during delivery.*

| Question | Blocks | Owner (role) | Needed by |
|---|---|---|---|
| [question] | [feature ID, or sign-off] | [role] | [date or phase] |

## 11. Gaps and inconsistencies
*Missing information, statements that conflict between sources, and anything in scope that discovery didn't support.*

- [gap or conflict] · [sections or sources involved]

## 12. Change log
*Every change after the first review, with the reason and who agreed it.*

| Version | Date | Change | Reason | Agreed by (role) |
|---|---|---|---|---|
| [0.2] | [date] | [what changed] | [why] | [role] |
