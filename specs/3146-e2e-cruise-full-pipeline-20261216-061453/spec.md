# Feature Specification: e2e cruise full pipeline (20261216-061453)

**Feature Branch**: `fabrik/issue-3146`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

End-to-end verification of the fabrik:cruise pipeline contract (#898).

## Trivial change

Append a single HTML comment line to `e2e/markers/cruise-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist):

```
<!-- cruise-pipeline-20261216-061453 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only. This issue verifies that cruise auto-advances through all
stages to Validate-complete without merging the PR, and that the issue closes
correctly after a human merges the PR."

## Background

This issue is an end-to-end smoke test of the `fabrik:cruise` label's pipeline contract (#898). Cruise should auto-advance an item through every stage up to and including Validate-complete. It must not auto-merge the PR or move the issue to Done. After a human merges the PR, the issue should close correctly.

The code change itself is deliberately trivial: one marker line appended to one file. That keeps the pipeline behaviour, not the change, as the thing under test. The timestamped marker (`20261216-061453`) makes this run's change distinguishable from earlier runs.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is added to the cruise marker file (Priority: P1)

The marker file `e2e/markers/cruise-full-pipeline.md` ends with the line `<!-- cruise-pipeline-20261216-061453 -->`, and nothing else in the repository changes.

**Why this priority**: This is the only deliverable. It gives the pipeline a real, reviewable diff to carry through every stage.

**Independent Test**: Inspect the PR diff. It touches exactly one file, `e2e/markers/cruise-full-pipeline.md`, and adds exactly one line at the end of that file.

**Acceptance Scenarios**:

1. **Given** the marker file already exists, **When** the change is applied, **Then** the exact line `<!-- cruise-pipeline-20261216-061453 -->` is appended as the last line and all existing content is unchanged.
2. **Given** the marker file does not exist, **When** the change is applied, **Then** the file is created and contains the marker line as its last line.

---

### User Story 2 - Cruise carries the item through the pipeline without merging (Priority: P1)

An item labelled `fabrik:cruise` advances automatically through every stage to Validate-complete. The PR stays open and unmerged, and the issue stays open until a human merges the PR.

**Why this priority**: This is the cruise contract under test.

**Independent Test**: Observe the item's stage progression and the PR state after Validate completes.

**Acceptance Scenarios**:

1. **Given** the issue carries `fabrik:cruise`, **When** each stage completes, **Then** the item advances to the next stage without human approval.
2. **Given** Validate has completed, **When** the pipeline settles, **Then** the PR is open and unmerged, and the issue is not moved to Done.
3. **Given** a human merges the PR after Validate-complete, **When** the merge completes, **Then** the issue closes correctly.

---

### Edge Cases

- If the marker file already contains this same marker line, the line is not duplicated.
- If the existing file does not end with a trailing newline, the marker still ends up on its own line.
- If both `fabrik:cruise` and `fabrik:yolo` were present, cruise would take precedence and the PR would still not be auto-merged. Only `fabrik:cruise` is applied here.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The file `e2e/markers/cruise-full-pipeline.md` MUST end with the line `<!-- cruise-pipeline-20261216-061453 -->`.
- **FR-002**: If `e2e/markers/cruise-full-pipeline.md` does not exist, it MUST be created, containing the marker line.
- **FR-003**: Existing content of the marker file, if any, MUST be preserved unchanged, with the marker appended after it.
- **FR-004**: The change MUST touch only `e2e/markers/cruise-full-pipeline.md`: one file, one added line, unless the file is being created.
- **FR-005**: The pipeline MUST NOT decompose this work into child issues.
- **FR-006**: The resulting PR MUST NOT be merged by the pipeline. Merging is a human action after Validate-complete.

### Key Entities *(if applicable)*

- **Marker file**: `e2e/markers/cruise-full-pipeline.md`, an append-only log of per-run marker comments for this e2e test.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR diff contains exactly one added line, `<!-- cruise-pipeline-20261216-061453 -->`, in exactly one file.
- **SC-002**: The item reaches Validate-complete with no human intervention between stages.
- **SC-003**: At Validate-complete, the PR is open and unmerged, and the issue is open and not in Done.
- **SC-004**: After a human merges the PR, the issue is closed.

## Assumptions

- The `e2e/markers/` directory may or may not exist. If it does not, creating the file creates it.
- The marker is an HTML comment so it does not alter the rendered content of the Markdown file.
- This single repository is the only one involved; no cross-repo behaviour is needed.

## Out of Scope *(optional)*

- Any change to engine, stage or label behaviour. This issue only verifies the existing cruise contract.
- Any file other than the marker file.
- Multi-repo scenarios.
- Decomposing the work into child issues.
