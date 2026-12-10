# S12: Report requester can return to on-demand request status

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** Comparison draft only; not selected for creation. **Parent:** F3 conceptually; retain existing reliability ownership unless explicitly approved otherwise. **Scope:** Later initiative.

**Story:** As a report requester, I want to return to an on-demand request's status so that navigating away does not make the request appear lost.

**Source:** PRD 4.3 F3.1; section 9; #5584 and #5560.

**Acceptance criteria**
1. Given an in-scope on-demand request is pending, When its entitled requester returns after navigation, Then the request is visible as pending.
2. Given an in-scope request completes after navigation, When its entitled requester returns, Then the request is visible as ready.
3. Given an in-scope request fails after navigation, When its entitled requester returns, Then the request is visible as failed.

**Dependencies/open questions:** Q4 report rollout scope and coverage by #5577/#5584; existing workers. Compare before deciding whether any new work is needed.

**Edges elsewhere:** Retrieval S06. Duplicate-click behavior exists in #5577 but is not added as a new PRD requirement here.

**INVEST flags:** E/T: rollout and overlap unresolved. I: existing reliability ownership. S: team confirmation after comparison.
