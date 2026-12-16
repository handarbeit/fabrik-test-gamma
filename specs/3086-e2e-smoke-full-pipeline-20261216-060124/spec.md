# Feature Specification: E2E smoke full-pipeline marker (20261216-060124)

**Feature Branch**: `fabrik/issue-3086`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "End-to-end single-repo pipeline smoke. Verify Fabrik can take an issue from Specify all the way to Done with a merged PR. Trivial change: append a single comment line to `e2e/markers/smoke-full-pipeline.md` at the very end of the file (create the file first if it doesn't already exist): `<!-- smoke-full-pipeline-20261216-060124 -->`. That's the entire change. One file, one line. Scope: single repo only — no cross-repo work. The Plan stage should NOT decompose. Labels: fabrik:yolo"

## Background

This issue is an end-to-end smoke test of the Fabrik pipeline. It checks that a single-repo issue can go from Specify through Research, Plan, Implement, Review and Validate to Done, ending in a merged PR. The code change is deliberately trivial so a failure points at the pipeline and not at the change. Each smoke run appends a uniquely timestamped marker line to a shared marker file, which makes each run's change distinguishable. The issue carries `fabrik:yolo`, so stages auto-advance and the PR is auto-merged once Validate completes.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Append the smoke marker line (Priority: P1)

A maintainer running the release smoke wants one new marker line added to the shared smoke marker file. The pipeline then delivers it as a merged PR with no manual intervention.

**Why this priority**: This is the whole change. It is also the only thing the pipeline run needs to prove.

**Independent Test**: After the PR merges, `e2e/markers/smoke-full-pipeline.md` on the default branch ends with the line `<!-- smoke-full-pipeline-20261216-060124 -->`. The lines before it are unchanged.

**Acceptance Scenarios**:

1. **Given** `e2e/markers/smoke-full-pipeline.md` exists with prior marker lines, **When** the pipeline implements this issue, **Then** the file's final line is `<!-- smoke-full-pipeline-20261216-060124 -->` and no existing line is modified or removed.
2. **Given** the issue is labelled `fabrik:yolo`, **When** every stage completes, **Then** the PR is merged and the issue reaches Done without manual steps.
3. **Given** the issue is single-repo and trivial, **When** the Plan stage runs, **Then** it produces no child issues.

---

### Edge Cases

- If the marker file does not exist when Implement runs, it is created containing just the marker line. It currently exists, so this is a fallback.
- If the file's last line has no trailing newline, the new marker still goes on its own line and is not joined to the previous one.
- If the marker line is already present, for example on a re-run, it is not duplicated.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The change appends exactly one line, `<!-- smoke-full-pipeline-20261216-060124 -->`, at the end of `e2e/markers/smoke-full-pipeline.md`.
- **FR-002**: The change modifies no other line of that file and no other file, apart from the spec file the engine commits for this issue.
- **FR-003**: If `e2e/markers/smoke-full-pipeline.md` does not exist, it is created with the marker line as its content.
- **FR-004**: The marker line appears exactly once in the file.
- **FR-005**: The work stays in a single repository, and the Plan stage does not decompose it into child issues.

### Key Entities *(if applicable)*

- **Smoke marker file**: `e2e/markers/smoke-full-pipeline.md`, an append-only log of one HTML-comment marker line per smoke run.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The issue reaches Done with a merged PR and no manual intervention.
- **SC-002**: The merged diff to the smoke marker file is exactly one added line, with zero deletions.
- **SC-003**: The marker file on the default branch contains the marker `smoke-full-pipeline-20261216-060124` exactly once.
- **SC-004**: No child issues are spawned.

## Assumptions

- The marker file already exists on the default branch, so "create if missing" is a fallback only.
- The marker format is an HTML comment, so it does not change how the markdown renders.
- `fabrik:yolo` provides the auto-advance and auto-merge behaviour. No human approval of the spec is needed.

## Out of Scope *(optional)*

- Any change to code, docs, or stage configuration.
- Any cross-repo work or issue decomposition.
- Cleanup or deduplication of older marker lines in the file.
