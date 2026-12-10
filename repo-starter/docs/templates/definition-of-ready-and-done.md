# Definition of Ready and Definition of Done

*Phase 5 and 6 · The team's shared bar for starting and finishing a story. Adjust to your team, then keep .github/copilot-instructions.md in step with it.*

## Definition of Ready (before a story enters a sprint)
- [ ] Linked to a PRD section (or business case, feature brief) and a parent feature
- [ ] Written as "As a [role], I want [capability] so that [benefit]"
- [ ] 3 to 5 acceptance criteria in Given / When / Then, including an error or edge case
- [ ] No unmeasured words in the criteria (fast, easy, flexible, secure, all)
- [ ] Dependencies named, with their status
- [ ] Open questions resolved, or listed with an owner and not blocking
- [ ] Passes INVEST; small enough for one sprint
- [ ] Sized by the team
- [ ] If it will go to the Copilot cloud agent: self-contained, with no dependency on another open item

## Definition of Done (story)
- [ ] Every acceptance criterion met and tested
- [ ] Code reviewed and merged by an engineer
- [ ] Automated tests pass; no new high-severity defects
- [ ] Product owner has accepted the story
- [ ] "ai-drafted" tag removed after human review
- [ ] Release notes entry drafted, if the change is visible to clients or internal teams
- [ ] Support, operations or job aid impact noted for the readiness package

## Definition of Done (feature or release)
- [ ] All stories done, or moved out with a recorded decision
- [ ] Trace check run: no unresolved lost, added or changed items
- [ ] Release notes and readiness package reviewed by their owners
- [ ] Success-measure tracker updated with the release date and the first measurement date
