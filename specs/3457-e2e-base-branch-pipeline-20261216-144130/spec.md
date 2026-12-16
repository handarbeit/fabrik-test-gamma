# Feature Specification: e2e base-branch pipeline (20261216-144130)

**Feature Branch**: `fabrik/issue-3457`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

End-to-end verification of the base:<branch> (non-default base branch)
pipeline contract — regression coverage for handarbeit/fabrik#1046,
validating the #1047 (issue<->PR linkage) and #1050 (review-gate data feed)
fixes.

## Trivial change

Append a single HTML comment line to `e2e/markers/base-branch-pipeline.md` at the very end of the file (create the file first if it doesn't already exist):

```
<!-- base-branch-pipeline-20261216-144130 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only, targeting the non-default base branch e2e-base-branch-20261216-144130 (already set via
the base:<branch> label applied at filing — do not add or remove labels)."

## Background

This issue exists as an end-to-end regression test for the `base:<branch>` pipeline contract (handarbeit/fabrik#1046). Work targeting a non-default base branch must flow through every pipeline stage. That includes issue↔PR linkage (the #1047 fix) and the data feed to the review gate (the #1050 fix). The code change is deliberately trivial so the pipeline itself is what gets exercised, not the change. The `base:e2e-base-branch-20261216-144130` label is already applied at filing and must not be added, removed or changed.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line lands on the non-default base branch (Priority: P1)

A pipeline run on this issue appends one marker line to `e2e/markers/base-branch-pipeline.md`. It opens a PR that targets `e2e-base-branch-20261216-144130`, not the repository's main branch.

**Why this priority**: This is the whole change, and it is what the e2e test checks.

**Independent Test**: After the run, `e2e/markers/base-branch-pipeline.md` on the PR branch ends with `<!-- base-branch-pipeline-20261216-144130 -->`. The PR's base is `e2e-base-branch-20261216-144130`.

**Acceptance Scenarios**:

1. **Given** the marker file already exists, **When** the change is made, **Then** the marker line is appended as the last line and existing content is unchanged.
2. **Given** the marker file does not exist, **When** the change is made, **Then** the file is created and contains the marker line.
3. **Given** the issue carries `base:e2e-base-branch-20261216-144130`, **When** the PR is opened, **Then** its base branch is `e2e-base-branch-20261216-144130`.

---

### Edge Cases

- The marker file exists but does not end with a newline: the marker still goes on its own line, at the end.
- The marker line is already present (a re-run): it is not duplicated.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The change MUST append exactly the line `<!-- base-branch-pipeline-20261216-144130 -->` at the very end of `e2e/markers/base-branch-pipeline.md`, creating the file first if it does not exist.
- **FR-002**: The change MUST touch only that one file and add only that one line.
- **FR-003**: The resulting PR MUST target the base branch `e2e-base-branch-20261216-144130` and MUST link to this issue.
- **FR-004**: No labels may be added to or removed from this issue as part of the work.
- **FR-005**: The work MUST NOT be decomposed into child issues.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The diff of the resulting PR against `e2e-base-branch-20261216-144130` is exactly one added line in one file.
- **SC-002**: The PR's base branch is `e2e-base-branch-20261216-144130`, and the issue and PR are linked in both directions.
- **SC-003**: The issue passes through all configured pipeline stages without manual intervention, and the review gate sees the PR's review data.

## Assumptions

- The `fabrik:cruise` label governs auto-advance, so no human approval of this spec is needed.
- The marker file's location and name are exactly as stated in the request.

## Out of Scope *(optional)*

- Any change other than the single marker line.
- Changes to the Fabrik engine, labels, or the base branch itself.
- Spawning child issues.

## Source References *(optional)*

- handarbeit/fabrik#1046, #1047, #1050
