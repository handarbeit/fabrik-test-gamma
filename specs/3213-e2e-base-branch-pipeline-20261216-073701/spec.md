# Feature Specification: e2e base-branch pipeline (20261216-073701)

**Feature Branch**: `fabrik/issue-3213`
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
<!-- base-branch-pipeline-20261216-073701 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only, targeting the non-default base branch e2e-base-branch-20261216-073701 (already set via
the base:<branch> label applied at filing — do not add or remove labels)."

## Background

This issue is a live end-to-end probe of the `base:<branch>` pipeline contract: an issue carrying a `base:<branch>` label must flow through every pipeline stage, with its branch, pull request and review gate all targeting that non-default base branch. It is regression coverage for handarbeit/fabrik#1046, validating the fixes in #1047 (the issue-to-PR linkage for non-default-base PRs) and #1050 (the data feed to the review gate).

The code change is deliberately minimal so that any failure points at the pipeline rather than at the change. The issue carries the labels `fabrik:cruise` and `base:e2e-base-branch-20261216-073701`. Both were applied at filing and must not be changed.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line lands on the non-default base branch (Priority: P1)

An operator running the e2e verification wants the pipeline to take a one-line marker change through every stage and land it on the non-default base branch `e2e-base-branch-20261216-073701`. The change is one appended HTML comment line in `e2e/markers/base-branch-pipeline.md`.

**Why this priority**: This is the only deliverable of the issue. It is the observable artifact that proves the pipeline contract held.

**Independent Test**: After the pipeline finishes, read `e2e/markers/base-branch-pipeline.md` on `e2e-base-branch-20261216-073701`. Its last line is exactly `<!-- base-branch-pipeline-20261216-073701 -->`.

**Acceptance Scenarios**:

1. **Given** `e2e/markers/base-branch-pipeline.md` exists on the base branch, **When** the change is made, **Then** the file's final line is `<!-- base-branch-pipeline-20261216-073701 -->` and all previous content is unchanged.
2. **Given** `e2e/markers/base-branch-pipeline.md` does not exist, **When** the change is made, **Then** the file is created containing the marker line.
3. **Given** the change is complete, **When** the diff is inspected, **Then** exactly one file is changed and exactly one line is added.

---

### User Story 2 - Pipeline honours the non-default base (Priority: P1)

The operator wants the pull request and its issue linkage to behave correctly for a non-default base branch, as the #1047 and #1050 fixes intend.

**Why this priority**: This is the purpose of the probe. The marker line is only the vehicle.

**Independent Test**: Inspect the pull request produced for this issue. Its base is `e2e-base-branch-20261216-073701`, and it is discoverable from the issue and carries the review-gate data.

**Acceptance Scenarios**:

1. **Given** the issue carries the label `base:e2e-base-branch-20261216-073701`, **When** the pipeline creates the pull request, **Then** the pull request targets `e2e-base-branch-20261216-073701` rather than the repository's other branches.
2. **Given** the pull request exists, **When** the pipeline evaluates the review gate, **Then** it finds the pull request linked to this issue and reads its review data.
3. **Given** the pipeline runs end to end, **When** it finishes, **Then** the labels on the issue are unchanged by hand: none added, none removed.

---

### Edge Cases

- The marker file already exists with no trailing newline: the marker line is still placed on its own final line, with existing content preserved.
- The marker file already contains the exact marker line (for example on a re-run): the line is not duplicated. A pre-existing identical final line means no change is needed.
- The `e2e/markers/` directory does not exist: it is created along with the file.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The file `e2e/markers/base-branch-pipeline.md` ends with the single line `<!-- base-branch-pipeline-20261216-073701 -->`, appended at the very end of the file.
- **FR-002**: If `e2e/markers/base-branch-pipeline.md` does not exist, it is created, containing the marker line.
- **FR-003**: The change touches exactly one file and adds exactly one line. Existing content of the file is not modified.
- **FR-004**: The change targets, and is delivered against, the non-default base branch `e2e-base-branch-20261216-073701`.
- **FR-005**: No labels are added to or removed from the issue by the work done for this issue.
- **FR-006**: The work is not decomposed into child issues.

### Key Entities *(if applicable)*

- **Marker file**: `e2e/markers/base-branch-pipeline.md`, a Markdown file whose trailing HTML comment line records that this run executed.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: On `e2e-base-branch-20261216-073701`, the last line of `e2e/markers/base-branch-pipeline.md` equals `<!-- base-branch-pipeline-20261216-073701 -->` after the pipeline completes.
- **SC-002**: The diff for this issue is exactly 1 file changed and 1 line added.
- **SC-003**: The pull request for this issue has `e2e-base-branch-20261216-073701` as its base and is linked to this issue.
- **SC-004**: The issue ends with the same label set it started with, apart from engine-managed state labels.

## Assumptions

- The marker comment is written exactly as given, including the timestamp `20261216-073701`, and is not parameterised.
- Where the marker file already exists, appending means a new final line after the existing content, with a newline separating it from any previous last line.
- Engine-managed state labels (stage and lock labels) may change during the pipeline. "Do not add or remove labels" applies to the user-facing labels set at filing.
- The `fabrik:cruise` label means the pipeline advances through stages automatically, so no human spec approval is expected.

## Out of Scope *(optional)*

- Any change other than the single marker line.
- Splitting the work into sub-issues or multi-part plans.
- Changes to Fabrik engine code, stage configuration or labels.
- Multi-repo or default-base-branch scenarios.

## Source References *(optional)*

- handarbeit/fabrik#1046 — base-branch pipeline regression being covered.
- #1047 — issue-to-PR linkage fix for non-default base branches.
- #1050 — review-gate data feed fix.
