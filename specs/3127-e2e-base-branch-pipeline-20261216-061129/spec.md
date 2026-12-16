# Feature Specification: e2e base-branch pipeline (20261216-061129)

**Feature Branch**: `fabrik/issue-3127`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "End-to-end verification of the base:<branch> (non-default base branch) pipeline contract — regression coverage for handarbeit/fabrik#1046, validating the #1047 (issue<->PR linkage) and #1050 (review-gate data feed) fixes. Append a single HTML comment line to `e2e/markers/base-branch-pipeline.md` at the very end of the file (create the file first if it doesn't already exist): `<!-- base-branch-pipeline-20261216-061129 -->`. That is the entire change. One file, one line. Plan should NOT decompose. Single repo only, targeting the non-default base branch e2e-base-branch-20261216-061129 (already set via the base:<branch> label applied at filing — do not add or remove labels."

## Background

This issue is a live end-to-end check of the pipeline's handling of issues that carry a `base:<branch>` label, which makes work fork from, and PRs target, a non-default base branch. It is regression coverage for handarbeit/fabrik#1046, validating the fixes in #1047 (linking the issue and its PR when the PR targets a non-default base) and #1050 (feeding the review gate the data it needs for such PRs). The code change is deliberately trivial, so that any failure comes from the pipeline's base-branch handling and not from the change itself.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line lands on the non-default base branch (Priority: P1)

An operator running the base-branch e2e check wants a one-line marker change to travel through every pipeline stage and merge into the non-default base branch `e2e-base-branch-20261216-061129`, so the run shows the `base:<branch>` contract works end to end.

**Why this priority**: It is the only deliverable. The check passes only if this change completes the pipeline against the non-default base.

**Independent Test**: After the pipeline finishes, `e2e/markers/base-branch-pipeline.md` on `e2e-base-branch-20261216-061129` ends with `<!-- base-branch-pipeline-20261216-061129 -->`, and the PR that carried the change targeted that branch.

**Acceptance Scenarios**:

1. **Given** the marker file does not exist on the base branch, **When** the change is implemented, **Then** the file exists and its last line is `<!-- base-branch-pipeline-20261216-061129 -->`.
2. **Given** the marker file already exists, **When** the change is implemented, **Then** the new line is appended at the end and existing content is unchanged.
3. **Given** the issue carries the `base:e2e-base-branch-20261216-061129` label, **When** the PR is created, **Then** it targets that branch and not the repository default.
4. **Given** the PR targets the non-default base, **When** the pipeline reaches the review and landing stages, **Then** the issue is linked to its PR and the review gate sees the PR's review data (the #1047 and #1050 behaviours).

---

### Edge Cases

- If the marker file exists but its last line has no trailing newline, the appended marker must still sit on its own line.
- If the marker line is already present, it must not be duplicated.
- The `base:<branch>` label must not be added, removed or changed by the work.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `e2e/markers/base-branch-pipeline.md` contains the line `<!-- base-branch-pipeline-20261216-061129 -->` as its final line, written as one appended line.
- **FR-002**: If the file does not exist, it is created, with the marker line as its content.
- **FR-003**: Content already in the file stays unchanged, and the marker line appears exactly once.
- **FR-004**: The change touches only that one file and adds only that one line.
- **FR-005**: The work is done on the issue branch and the PR targets `e2e-base-branch-20261216-061129`, as the `base:` label directs.
- **FR-006**: The work does not add or remove any labels on the issue.
- **FR-007**: The work stays a single unit; Plan does not decompose it or spawn child issues.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The merged diff against `e2e-base-branch-20261216-061129` is exactly one file, with one added line (or the whole file if newly created), and the line is the marker above.
- **SC-002**: The PR's base branch is `e2e-base-branch-20261216-061129`, and the issue and PR are linked.
- **SC-003**: The item moves through all pipeline stages with no pause caused by base-branch handling.

## Assumptions

- The branch `e2e-base-branch-20261216-061129` exists on the remote and is the one the label names.
- The marker file is absent from the base branch at this time. The check on the issue branch found no such file, so the change creates it.
- The single `<!-- … -->` line is the full file content when the file is created. No heading or other text is added.
- This is a single-repo change with no cross-repo effects.

## Out of Scope *(optional)*

- Changes to the engine, stage configs, docs or tests.
- Any other file under `e2e/markers/`.
- Modifying labels on the issue.
- Decomposing the work or spawning child issues.

## Source References *(optional)*

- handarbeit/fabrik#1046 (regression covered), #1047 (issue<->PR linkage fix), #1050 (review-gate data feed fix)
