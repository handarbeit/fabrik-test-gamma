# Feature Specification: e2e cruise full pipeline (20261216-070757)

**Feature Branch**: `fabrik/issue-3175`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

End-to-end verification of the fabrik:cruise pipeline contract (#898).

## Trivial change

Append a single HTML comment line to `e2e/markers/cruise-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist):

```
<!-- cruise-pipeline-20261216-070757 -->
```

That is the entire change. One file, one line. Plan should NOT decompose.

## Scope

Single repo only. This issue verifies that cruise auto-advances through all
stages to Validate-complete without merging the PR, and that the issue closes
correctly after a human merges the PR."

## Background

This issue is a live end-to-end check of the `fabrik:cruise` label contract (#898). Under cruise, an item auto-advances through every pipeline stage up to Validate-complete, but the engine does not auto-merge the PR or advance the issue to Done. A human merges the PR, and the issue should then close correctly. The code change is deliberately trivial (one appended comment line) so that any failure points at pipeline behavior, not at the change.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is appended (Priority: P1)

The marker file `e2e/markers/cruise-full-pipeline.md` ends with the line `<!-- cruise-pipeline-20261216-070757 -->`. The file is created first if it does not already exist.

**Why this priority**: It is the only code change, and it gives the pipeline a real diff and PR to carry through every stage.

**Independent Test**: Inspect the final PR diff. The only change is one added line at the end of `e2e/markers/cruise-full-pipeline.md`.

**Acceptance Scenarios**:

1. **Given** the marker file exists, **When** the change is implemented, **Then** the exact line `<!-- cruise-pipeline-20261216-070757 -->` is the last line of the file and no other lines are altered.
2. **Given** the marker file does not exist, **When** the change is implemented, **Then** the file is created containing the marker line as its final line.

---

### User Story 2 - Cruise advances through all stages without merging (Priority: P1)

With `fabrik:cruise` on the issue, the item moves through Specify, Research, Plan, Implement, Review and Validate automatically. At Validate-complete the PR is left unmerged and the issue is not moved to Done.

**Why this priority**: This is the contract (#898) the test exists to verify.

**Independent Test**: Observe the board and PR after Validate completes. The issue is at Validate with the completion label, and the PR is open and unmerged.

**Acceptance Scenarios**:

1. **Given** the issue carries `fabrik:cruise`, **When** each stage completes, **Then** the engine advances to the next stage without human approval.
2. **Given** Validate has completed, **When** the engine evaluates the landing decision, **Then** it neither merges the PR nor advances the issue to Done.

---

### User Story 3 - Issue closes after a human merge (Priority: P2)

After a human merges the PR, the issue closes correctly and reaches Done.

**Why this priority**: It confirms the hand-off after cruise stops at Validate-complete.

**Independent Test**: Merge the PR by hand and confirm the issue closes and reaches Done.

**Acceptance Scenarios**:

1. **Given** the PR is open at Validate-complete, **When** a human merges it, **Then** the issue closes and moves to Done.

---

### Edge Cases

- The marker file already exists with or without a trailing newline: the new line must still be appended as its own final line.
- Plan must not decompose the work or spawn child issues.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The line `<!-- cruise-pipeline-20261216-070757 -->` is appended as the last line of `e2e/markers/cruise-full-pipeline.md`.
- **FR-002**: If `e2e/markers/cruise-full-pipeline.md` does not exist, it is created so that it contains the marker line.
- **FR-003**: The change touches exactly one file and adds exactly one line, with no other modifications.
- **FR-004**: The work is implemented as a single unit; Plan does not decompose it into child issues.
- **FR-005**: Under `fabrik:cruise`, the issue auto-advances through all stages to Validate-complete without human approval.
- **FR-006**: At Validate-complete under cruise, the PR is not auto-merged and the issue is not advanced to Done.
- **FR-007**: After a human merges the PR, the issue closes correctly.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The PR diff contains exactly one added line and one changed file.
- **SC-002**: The issue reaches Validate-complete with no manual stage approvals.
- **SC-003**: The PR is still unmerged when Validate completes.
- **SC-004**: After the human merge, the issue is closed and in Done.

## Assumptions

- The marker directory `e2e/markers/` is the established location for e2e marker files.
- Only this repository is involved; no cross-repo work.

## Out of Scope

- Any change besides the single marker line.
- Child issue spawning or decomposition.
- Auto-merging the PR (the human merge is part of the test, not the engine's job under cruise).
- Changes to the pipeline or cruise behavior itself.
