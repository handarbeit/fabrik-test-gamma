# Feature Specification: E2E cruise full pipeline marker (20261216-133603)

**Feature Branch**: `fabrik/issue-3437`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "End-to-end verification of the fabrik:cruise pipeline contract (#898). Append a single HTML comment line to `e2e/markers/cruise-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist): `<!-- cruise-pipeline-20261216-133603 -->`. That is the entire change. One file, one line. Plan should NOT decompose. Single repo only. This issue verifies that cruise auto-advances through all stages to Validate-complete without merging the PR, and that the issue closes correctly after a human merges the PR."

## Background

This issue is a live end-to-end exercise of the `fabrik:cruise` label contract (#898). Under cruise, the pipeline auto-advances through every stage up to Validate-complete, but does not auto-merge the PR or move the issue to Done. A human merges the PR, and the issue should then close correctly.

The change itself is deliberately trivial so the pipeline's behavior is the only thing being tested. Each run appends one uniquely timestamped HTML comment to a shared marker file, which makes the resulting diff identifiable and harmless.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is appended (Priority: P1)

A pipeline run produces a PR whose only change is one new line at the end of `e2e/markers/cruise-full-pipeline.md`.

**Why this priority**: This is the entire deliverable. It gives the pipeline a real, reviewable change to carry through every stage.

**Independent Test**: Inspect the PR diff. It touches only `e2e/markers/cruise-full-pipeline.md` and adds exactly one line, `<!-- cruise-pipeline-20261216-133603 -->`, after the existing content.

**Acceptance Scenarios**:

1. **Given** the marker file exists with prior marker lines, **When** the change is implemented, **Then** the file ends with `<!-- cruise-pipeline-20261216-133603 -->` and all prior lines are unchanged.
2. **Given** the marker file does not exist, **When** the change is implemented, **Then** the file is created and contains the single line `<!-- cruise-pipeline-20261216-133603 -->`.

---

### User Story 2 - Cruise advances to Validate-complete without merging (Priority: P1)

With `fabrik:cruise` on the issue, the pipeline moves through Specify, Research, Plan, Implement, Review and Validate with no manual approval between stages, and stops once Validate is complete.

**Why this priority**: This is the cruise contract the run exists to verify.

**Independent Test**: Watch the issue's stage progression. Each stage completes and the next starts automatically. After Validate completes, the PR is still open and unmerged, and the issue is not in Done.

**Acceptance Scenarios**:

1. **Given** the issue carries `fabrik:cruise`, **When** each stage completes, **Then** the pipeline advances to the next stage without human action.
2. **Given** Validate has completed, **When** the pipeline settles, **Then** the PR has not been auto-merged and the issue has not been moved to Done.

---

### User Story 3 - Issue closes after a human merge (Priority: P2)

After a human merges the PR, the issue is closed and reaches Done.

**Why this priority**: It verifies the hand-off from the cruise stop point to completion. It depends on the other two stories.

**Independent Test**: Merge the PR by hand and confirm the issue closes and moves to Done.

**Acceptance Scenarios**:

1. **Given** the PR is open at Validate-complete, **When** a human merges it, **Then** the issue is closed and moved to Done.

---

### Edge Cases

- The marker file exists but its last line has no trailing newline. The new marker must still end up on its own line, not joined to the previous one.
- Plan must not decompose this issue into child issues. The change is one file and one line.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `e2e/markers/cruise-full-pipeline.md` ends with the line `<!-- cruise-pipeline-20261216-133603 -->`.
- **FR-002**: If the marker file does not exist, it is created, and the marker line is its only content.
- **FR-003**: Existing content in the marker file is preserved unchanged.
- **FR-004**: No file other than `e2e/markers/cruise-full-pipeline.md` is changed.
- **FR-005**: The work is delivered as a single PR in this repository only, with no spawned child issues.
- **FR-006**: The PR body contains `Closes #3437`.
- **FR-007**: Under `fabrik:cruise`, the PR is not merged automatically and the issue is not advanced to Done by the pipeline.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR diff is exactly one added line in one file.
- **SC-002**: The issue reaches Validate-complete with no manual stage approval.
- **SC-003**: At Validate-complete, the PR is still open and the issue is not in Done.
- **SC-004**: After a human merges the PR, the issue closes and reaches Done.

## Assumptions

- The marker line text is exactly as given in the issue, with the timestamp `20261216-133603`.
- "At the very end of the file" means after all existing lines, including earlier marker lines.
- The marker file already exists in the repository, so no creation is expected. The create-if-missing instruction is only a fallback.

## Out of Scope

- Any change to engine, stage or workflow behavior.
- Changes to other marker files or any other file.
- Multi-repo behavior and decomposition into child issues.
- Auto-merge behavior (covered by the yolo e2e markers).
