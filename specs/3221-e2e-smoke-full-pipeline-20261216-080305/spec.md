# Feature Specification: E2E smoke full-pipeline marker (20261216-080305)

**Feature Branch**: `fabrik/issue-3221`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

End-to-end single-repo pipeline smoke. Verify Fabrik can take an issue from Specify all the way to Done with a merged PR.

## Trivial change

Append a single comment line to `e2e/markers/smoke-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist):

```
<!-- smoke-full-pipeline-20261216-080305 -->
```

That's the entire change. One file, one line.

## Scope

Single repo only — no cross-repo work. The Plan stage should NOT decompose.

## Labels

fabrik:yolo"

## Background

This issue is an end-to-end smoke test of the Fabrik pipeline. It exercises a single-repo issue through every stage (Specify, Research, Plan, Implement, Review, Validate) to a merged PR and Done. The code change is deliberately trivial so that any failure is attributable to the pipeline and not the change. The issue carries `fabrik:yolo`, so stages auto-advance and the PR is auto-merged on Validate completion.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is appended and merged through the full pipeline (Priority: P1)

An operator runs the smoke test and expects the issue to reach Done with a merged PR whose only change is one new line at the end of the smoke marker file.

**Why this priority**: This is the sole purpose of the issue; it proves the pipeline works end to end.

**Independent Test**: After the PR merges, the marker file on the default branch ends with the new marker line, and the implementer's change touches only that file and adds only that line (the engine-committed spec artifact under `specs/` is not part of the implementer's change).

**Acceptance Scenarios**:

1. **Given** the marker file already exists with earlier marker lines, **When** the pipeline completes Implement, **Then** the file's last line is exactly `<!-- smoke-full-pipeline-20261216-080305 -->` and all earlier lines are unchanged.
2. **Given** the issue carries `fabrik:yolo`, **When** Validate completes, **Then** the PR is merged and the issue reaches Done without human intervention.
3. **Given** the work is single-repo, **When** Plan runs, **Then** it produces no child issues.

---

### Edge Cases

- The marker file's last line has no trailing newline: the new marker must still land on its own line, not be joined to the previous one.
- The marker line is already present (e.g. a retry after a partial run): it must not be duplicated.
- If the file did not exist, it is created containing just the marker line (not the case at the time of writing; the file exists).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The smoke marker file (`e2e/markers/smoke-full-pipeline.md`) MUST end with the line `<!-- smoke-full-pipeline-20261216-080305 -->`, appended after all existing content.
- **FR-002**: Existing content of the marker file MUST remain unchanged.
- **FR-003**: The marker line MUST appear exactly once in the file.
- **FR-004**: The implementer's change MUST consist of exactly one file and one added line, and MUST NOT include cross-repo work. The engine-committed spec artifact (`specs/3221-*/spec.md`) is a pipeline by-product and is exempt.
- **FR-005**: The Plan stage MUST NOT decompose this work into child issues.
- **FR-006**: The PR MUST include `Closes #3221` so Fabrik can discover it.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The issue reaches Done with its linked PR merged, with no manual intervention.
- **SC-002**: Excluding the engine-committed spec artifact under `specs/`, the merged PR's diff is exactly one file with exactly one added line.
- **SC-003**: No child issues are spawned.

## Assumptions

- The marker file already exists with prior timestamped marker lines, so no creation is needed.
- The `fabrik:yolo` label is the only automation control needed; no human approval gate is expected.

## Out of Scope *(optional)*

- Any change other than the single marker line.
- Cross-repo work and Plan-stage decomposition.
- Changes to Fabrik engine code, docs, or stage configuration.
