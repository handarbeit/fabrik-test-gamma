# Feature Specification: E2E smoke full-pipeline (20261216-122929)

**Feature Branch**: `fabrik/issue-3382`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "End-to-end single-repo pipeline smoke. Verify Fabrik can take an issue from Specify all the way to Done with a merged PR. Trivial change: append a single comment line to `e2e/markers/smoke-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist): `<!-- smoke-full-pipeline-20261216-122929 -->`. That's the entire change. One file, one line. Scope: single repo only — no cross-repo work. The Plan stage should NOT decompose. Labels: fabrik:yolo"

## Background

This issue is an end-to-end smoke test of the Fabrik pipeline. It checks that a single-repo issue can move through every stage (Specify, Research, Plan, Implement, Review, Validate) and reach Done with a merged PR. The code change is deliberately trivial so that any failure points at the pipeline, not the change. The issue carries `fabrik:yolo`, so stages auto-advance and the PR is merged automatically once Validate completes.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Marker line is appended and merged through the full pipeline (Priority: P1)

An operator runs the pipeline on this issue. It ends with a merged PR that adds the unique marker line to the end of the smoke-test marker file, and the issue is in Done.

**Why this priority**: This is the only purpose of the issue. It shows the pipeline works end to end.

**Independent Test**: After the PR merges, check that `e2e/markers/smoke-full-pipeline.md` on the default branch ends with the line `<!-- smoke-full-pipeline-20261216-122929 -->`, and that the issue is closed and in Done.

**Acceptance Scenarios**:

1. **Given** the marker file already exists, **When** the change is implemented, **Then** the file's existing content is unchanged and one new final line `<!-- smoke-full-pipeline-20261216-122929 -->` is appended.
2. **Given** the marker file does not exist, **When** the change is implemented, **Then** the file is created at `e2e/markers/smoke-full-pipeline.md` containing the marker line.
3. **Given** the issue is labelled `fabrik:yolo`, **When** each stage completes, **Then** the pipeline advances through to Done without waiting for human approval, and the linked PR is merged.

---

### Edge Cases

- The marker file exists but does not end with a newline: the marker must still land on its own line, not appended to the previous line.
- The marker file exists and already contains this exact marker line: the line must not be duplicated.
- The Plan stage must not decompose the work into child issues.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The file `e2e/markers/smoke-full-pipeline.md` ends with exactly one occurrence of the line `<!-- smoke-full-pipeline-20261216-122929 -->` after the change.
- **FR-002**: If `e2e/markers/smoke-full-pipeline.md` does not exist, it is created containing the marker line.
- **FR-003**: The change touches only `e2e/markers/smoke-full-pipeline.md` and adds only the one marker line, with no other files or content changes.
- **FR-004**: The work is done in this repository only, with no cross-repo changes and no child issues spawned.
- **FR-005**: The change is delivered as a PR that closes this issue and is merged, and the issue reaches Done.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The default branch's `e2e/markers/smoke-full-pipeline.md` ends with `<!-- smoke-full-pipeline-20261216-122929 -->`.
- **SC-002**: The merged PR's diff touches exactly one file and adds exactly one non-blank line.
- **SC-003**: The issue reaches Done with its linked PR merged, and no human intervention was needed beyond the initial `fabrik:yolo` label.
- **SC-004**: No child or sibling issues were created by the pipeline for this issue.

## Assumptions

- The marker file is a Markdown file, so an HTML comment line is a valid, invisible addition.
- A trailing newline after the marker line is acceptable and expected.
- `fabrik:yolo` is already applied, so no human approval of the spec is needed.

## Out of Scope *(optional)*

- Any change outside `e2e/markers/smoke-full-pipeline.md`.
- Cross-repo work or decomposition into child issues.
- Changes to pipeline, engine or stage configuration.
