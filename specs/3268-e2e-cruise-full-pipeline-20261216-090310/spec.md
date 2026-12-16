# Feature Specification: e2e cruise full pipeline marker (20261216-090310)

**Feature Branch**: `fabrik/issue-3268`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

End-to-end verification of the fabrik:cruise pipeline contract (#898).

## Trivial change

Append a single HTML comment line to `e2e/markers/cruise-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist):

```
<!-- cruise-pipeline-20261216-090310 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only. This issue verifies that cruise auto-advances through all
stages to Validate-complete without merging the PR, and that the issue closes
correctly after a human merges the PR."

## Background

This issue is a live end-to-end check of the `fabrik:cruise` contract (#898). Under cruise, an issue auto-advances through every stage to Validate-complete but the PR is not auto-merged, and the issue is not moved to Done until a human merges the PR. The change itself is deliberately trivial, so any failure observed is attributable to the pipeline and not to the work. The marker file `e2e/markers/cruise-full-pipeline.md` already exists and holds one marker line per earlier run; this run adds its own line.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Record this run's marker line (Priority: P1)

An operator running the cruise e2e check needs this run to leave exactly one identifiable trace in the repository, so the run can be matched to a PR and verified.

**Why this priority**: This is the whole change. Without it the run has nothing to deliver through the pipeline.

**Independent Test**: Diff the PR against `main`. It touches only the marker file (plus the engine's own spec artifact) and adds exactly the one marker line.

**Acceptance Scenarios**:

1. **Given** `e2e/markers/cruise-full-pipeline.md` exists with earlier marker lines, **When** the change is made, **Then** the file's final line is `<!-- cruise-pipeline-20261216-090310 -->` and every earlier line is unchanged.
2. **Given** the file does not exist, **When** the change is made, **Then** the file is created containing that single line.

---

### User Story 2 - Cruise drives the pipeline without merging (Priority: P1)

The operator needs to confirm that cruise carries the issue through all stages automatically and stops at Validate-complete with the PR still open.

**Why this priority**: This is the contract under test (#898).

**Independent Test**: Watch the issue from Specify through Validate. No human action is needed to advance, and the PR remains unmerged at Validate-complete.

**Acceptance Scenarios**:

1. **Given** the issue carries `fabrik:cruise`, **When** each stage completes, **Then** the issue advances to the next stage with no manual approval.
2. **Given** Validate has completed, **When** the pipeline settles, **Then** the PR is open and unmerged and the issue is not in Done.
3. **Given** a human merges the PR, **When** the merge completes, **Then** the issue closes and reaches Done.

---

### Edge Cases

- The marker file lacks a trailing newline: the new line must still end up on its own line, not joined to the previous one.
- The marker already exists in the file (a rerun): it is not added a second time.
- Planning must not split this one-line change into child issues.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `e2e/markers/cruise-full-pipeline.md` MUST end with the line `<!-- cruise-pipeline-20261216-090310 -->`, appended at the very end of the file.
- **FR-002**: All pre-existing content of the marker file MUST remain unchanged.
- **FR-003**: If the marker file does not exist, it MUST be created containing only the marker line.
- **FR-004**: The change MUST consist of exactly one file and one added line, apart from the engine-written spec artifact.
- **FR-005**: The work MUST NOT be decomposed into child issues.
- **FR-006**: The PR MUST NOT be merged by the pipeline. Merging is a human action after Validate-complete.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR diff against `main` adds exactly one line, the marker above, to the marker file, with no deletions.
- **SC-002**: The issue reaches Validate-complete with no manual stage advancement.
- **SC-003**: At Validate-complete the linked PR is open and unmerged.
- **SC-004**: After a human merges the PR, the issue is closed.

## Assumptions

- The marker file already exists in the repository, so the "create if missing" path is a fallback only.
- The marker line is a literal timestamped string and is not computed.
- The engine's own spec artifact for this issue is not counted against the one-file rule.

## Out of Scope

- Any change to engine, stage, or plugin code.
- Cleanup or reformatting of earlier marker lines.
- Verifying cruise behaviour in other repositories.
