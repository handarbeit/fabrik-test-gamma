# Feature Specification: Improve the README

**Feature Branch**: `fabrik/issue-3298`
**Created**: 2026-12-16
**Status**: Draft
**Input**: User description: "Verify FABRIK_BLOCKED_ON_INPUT pause + resume. Deliberately ambiguous: Make the README "better". That is all. Specify should immediately notice this is wildly under-specified and emit FABRIK_BLOCKED_ON_INPUT asking for clarification (instead of proceeding to Research with assumptions). The engine should then pause the issue with `fabrik:paused` and `fabrik:awaiting-input`. This issue is filed by the e2e harness, which will post a clarifying comment to resume. Regression coverage: #733 / FABRIK_BLOCKED_ON_INPUT marker; ed46b7fc — fabrik:awaiting-input clears on FABRIK_STAGE_COMPLETE"

## Background

This issue is an e2e harness scenario. It checks that Fabrik pauses for human input when a request is too vague to specify, instead of proceeding on assumptions. The only requirement stated is that the repository README should be made "better", with no definition of "better", no target audience and no success measure.

The current README (`README.md`) opens with a title, then a large number of HTML marker comments left by earlier harness runs. After those it has a short description of the repository as a test bed for Fabrik, a statement that it is not a real project, and a "Layout" section. Whether any of these are wrong, missing or unwanted is not stated.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - A clearer README for its readers (Priority: P1)

A reader opens the README and quickly understands what the repository is and how it is used. The specific improvement is pending the answers under Open Questions.

**Why this priority**: It is the only goal of the issue.

**Independent Test**: A reviewer reads the updated README and checks it against the agreed improvement criteria.

**Acceptance Scenarios**:

1. **Given** the current README, **When** the agreed improvement is applied, **Then** the README meets the criteria agreed in the answers to the Open Questions.

---

### Edge Cases

- Harness-written marker comments in the README may be relied on by other e2e tests. Removing or reordering them could break those tests. [NEEDS CLARIFICATION: see Open Questions]

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The README MUST be improved along the dimension(s) the requester names. [NEEDS CLARIFICATION: which dimension(s) of "better"?]
- **FR-002**: The change MUST NOT break any harness behaviour that depends on the README's existing content. [NEEDS CLARIFICATION: may the marker comments be changed or removed?]

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The updated README satisfies each improvement criterion the requester agrees to, as confirmed by a reviewer. (Criteria pending.)

## Assumptions

- The README is the only file in scope, since the issue names no other.
- This repository is a test bed, so improvements should not misrepresent it as a real project.

## Source References

- `README.md` in this repository
