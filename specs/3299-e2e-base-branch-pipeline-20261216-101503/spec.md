# Feature Specification: e2e base-branch pipeline marker (20261216-101503)

**Feature Branch**: `fabrik/issue-3299`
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
<!-- base-branch-pipeline-20261216-101503 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only, targeting the non-default base branch e2e-base-branch-20261216-101503 (already set via
the base:<branch> label applied at filing — do not add or remove labels)."

## Background

This issue is an end-to-end regression probe for the `base:<branch>` (non-default base branch) pipeline contract, covering handarbeit/fabrik#1046. It validates two earlier fixes: #1047 (issue↔PR linkage for PRs targeting a non-default base) and #1050 (the review gate receiving the correct data for such PRs). The code change is deliberately trivial. Its only purpose is to give the pipeline a minimal, low-risk change to carry from Specify through to merge on a non-default base branch.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line lands on the non-default base branch (Priority: P1)

The pipeline appends one marker comment line to `e2e/markers/base-branch-pipeline.md`. It does this through a PR that targets `e2e-base-branch-20261216-101503`, not the repository's default branch.

**Why this priority**: This is the whole change, and the whole point of the e2e run is that it travels the non-default-base path.

**Independent Test**: After the pipeline completes, `e2e/markers/base-branch-pipeline.md` on `e2e-base-branch-20261216-101503` ends with the marker line `<!-- base-branch-pipeline-20261216-101503 -->`. The PR's base branch is `e2e-base-branch-20261216-101503`.

**Acceptance Scenarios**:

1. **Given** `e2e/markers/base-branch-pipeline.md` does not exist on the base branch, **When** the change is implemented, **Then** the file exists and its last line is `<!-- base-branch-pipeline-20261216-101503 -->`.
2. **Given** the file already exists, **When** the change is implemented, **Then** the marker line is appended at the very end and existing content is unchanged.
3. **Given** the issue carries the label `base:e2e-base-branch-20261216-101503`, **When** the PR is created, **Then** the PR targets that branch and not the default branch.

---

### Edge Cases

- The file exists but its last line has no trailing newline: the marker must still appear on its own line.
- The marker line is already present (for example, a retry after a partial run): it must not be duplicated.
- The `base:` label must not be added, removed, or altered by the work.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The file `e2e/markers/base-branch-pipeline.md` MUST end with the single line `<!-- base-branch-pipeline-20261216-101503 -->`, appended at the very end of the file. If the file does not exist, it is created first.
- **FR-002**: The change MUST consist of exactly one file and one added line, and MUST NOT be decomposed into child issues.
- **FR-003**: The resulting PR MUST target the non-default base branch `e2e-base-branch-20261216-101503`.
- **FR-004**: The marker line MUST appear exactly once in the file.
- **FR-005**: The work MUST NOT add, remove, or modify any issue labels, including `base:e2e-base-branch-20261216-101503` and `fabrik:cruise`.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR diff contains exactly one changed file, `e2e/markers/base-branch-pipeline.md`, with exactly one added line, the marker.
- **SC-002**: The PR's base branch is `e2e-base-branch-20261216-101503`, and the issue is linked to the PR.
- **SC-003**: The pipeline progresses through its stages on the non-default base without human intervention, because the issue is labeled `fabrik:cruise`.

## Assumptions

- Only one repository is involved, and the base branch `e2e-base-branch-20261216-101503` already exists on the remote.
- The marker is an HTML comment, so it does not affect the rendered content of the file.
- Existing content in the marker file, if any, is preserved as-is.

## Out of Scope

- Any change beyond the single marker line.
- Changes to engine behavior, labels, or other e2e markers.
- Decomposing the work into child issues.
