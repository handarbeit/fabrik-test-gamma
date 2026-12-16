# Feature Specification: E2E cross-repo spawn (gamma depends on delta)

**Feature Branch**: `fabrik/issue-3240`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

Verify cross-repo decomposition works end-to-end. Plan should spawn a sub-issue in handarbeit/fabrik-test-delta because the work requires changes in both repos in strict order.

## What needs to change

### In handarbeit/fabrik-test-delta (the beta repo)
- Add an exported function HelloE2E202612160825484718() string to pkg/greeting/greeting.go returning the literal string \"e2e-cross-repo-spawn-20261216-082548-4718\".
- Add a test for it in pkg/greeting/greeting_test.go.

### In handarbeit/fabrik-test-gamma (this repo)
- Update main.go to call greeting.HelloE2E202612160825484718() (in addition to whatever it already does) and print the result.
- Run go mod tidy if needed.

## Constraint

Beta must land first because alpha cannot import a function that does not yet exist. Plan should emit a FABRIK_SPAWN_CHILD_BEGIN block targeting the beta repo to decompose. Use the exact function name and string literal given above verbatim — do not invent your own; a per-run-unique token is already baked into them, and this scenario's final assertion depends on that exact text landing in the beta repo.

This is an e2e regression test for #803 (on-demand spawn-target repo init) and #1308 (per-run-unique fixture token)."

## Background

This issue is an end-to-end regression scenario for cross-repo decomposition. It exercises two behaviours:

- **#803**: on-demand initialization of a spawn-target repo.
- **#1308**: the per-run-unique fixture token.

The work is deliberately split across two repositories with a strict ordering dependency. `handarbeit/fabrik-test-delta` (referred to in the original request as "the beta repo") must gain a new exported greeting function first. `handarbeit/fabrik-test-gamma` (this repo, referred to as "alpha") then consumes it. Alpha cannot import a function that does not yet exist, so the work cannot be done in one repo alone. This forces the pipeline to decompose it: Plan is expected to emit a child-spawn block targeting the delta repo.

The function name and string literal contain a per-run-unique token (`20261216082548` / `4718`). The scenario's final assertion checks that exactly this text landed in the delta repo, so the values must be used verbatim and never substituted.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Delta repo exposes the unique greeting function (Priority: P1)

The delta repo's greeting package gains an exported function that returns the per-run-unique string, with a test. This is the prerequisite change and must land first.

**Why this priority**: Everything else depends on it, and the scenario's final assertion inspects exactly this text in the delta repo.

**Independent Test**: In the delta repo, run the greeting package tests. The new test passes and asserts the function returns `e2e-cross-repo-spawn-20261216-082548-4718`.

**Acceptance Scenarios**:

1. **Given** the delta repo's greeting package, **When** `HelloE2E202612160825484718()` is called, **Then** it returns exactly `e2e-cross-repo-spawn-20261216-082548-4718`.
2. **Given** the delta repo's greeting test file, **When** the package tests are run, **Then** a test covering the new function exists and passes.

---

### User Story 2 - Gamma repo consumes the delta function (Priority: P2)

This repo's entry point calls the new delta function, in addition to its existing behaviour, and prints the result.

**Why this priority**: It depends on User Story 1 and demonstrates that the cross-repo ordering was respected.

**Independent Test**: Once the delta change is available, build and run this repo's program. It still does what it did before and also prints `e2e-cross-repo-spawn-20261216-082548-4718`.

**Acceptance Scenarios**:

1. **Given** the delta change is available to this repo, **When** the program runs, **Then** its existing output is unchanged and the unique string is printed in addition.
2. **Given** the dependency set changed, **When** the module is tidied (if needed), **Then** the build succeeds with no unresolved imports.

---

### User Story 3 - Pipeline decomposes the work across repos in order (Priority: P1)

The pipeline splits the work into a child issue in the delta repo, which completes first, and the gamma change, which completes after.

**Why this priority**: This is the purpose of the scenario (the regression test for #803 and #1308).

**Independent Test**: Run the scenario and observe that Plan produces a child-spawn block targeting the delta repo, that the delta child is created and completed, and that the gamma work does not land before it.

**Acceptance Scenarios**:

1. **Given** this issue reaches Plan, **When** Plan decomposes the work, **Then** it emits a child-spawn block targeting `handarbeit/fabrik-test-delta`.
2. **Given** the child issue exists in the delta repo, **When** the gamma work proceeds, **Then** the gamma change lands only after the delta change.

---

### Edge Cases

- The delta repo may need on-demand initialization as a spawn target (#803); the child must still be created and worked.
- The function name or string literal must not be altered, "corrected" or regenerated; a per-run-unique token is already baked in (#1308).
- Gamma's existing `main.go` behaviour must not regress when the new call is added.
- If the delta function is not yet available, the gamma change must not be merged or built against it.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: In `handarbeit/fabrik-test-delta`, `pkg/greeting/greeting.go` MUST export a function `HelloE2E202612160825484718() string` that returns exactly `e2e-cross-repo-spawn-20261216-082548-4718`.
- **FR-002**: In `handarbeit/fabrik-test-delta`, `pkg/greeting/greeting_test.go` MUST contain a test covering that function and passing.
- **FR-003**: In `handarbeit/fabrik-test-gamma`, `main.go` MUST call `greeting.HelloE2E202612160825484718()` in addition to its existing behaviour and print the result.
- **FR-004**: In `handarbeit/fabrik-test-gamma`, the module's dependency files MUST be tidied (`go mod tidy`) if the change requires it.
- **FR-005**: The delta repo change MUST land before the gamma repo change.
- **FR-006**: Plan MUST decompose the work by emitting a `FABRIK_SPAWN_CHILD_BEGIN` block that targets the delta repo.
- **FR-007**: The function name and string literal MUST be used verbatim, with no renaming, regeneration or alternative token.

### Key Entities

- **Delta repo (`handarbeit/fabrik-test-delta`)**: The "beta" repo, the spawn target that provides the greeting function.
- **Gamma repo (`handarbeit/fabrik-test-gamma`)**: This repo ("alpha"), the consumer of the greeting function.
- **Per-run-unique token**: The fixed text baked into the function name and string literal that the scenario's final assertion checks.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The delta repo contains the exact function `HelloE2E202612160825484718` returning `e2e-cross-repo-spawn-20261216-082548-4718`, and its package tests pass.
- **SC-002**: A child issue targeting the delta repo is created by decomposition, rather than the whole change being made in one repo.
- **SC-003**: The gamma program prints the unique string, retains its previous output, and builds and tests cleanly.
- **SC-004**: The delta change is merged before the gamma change is merged.

## Assumptions

- "Beta repo" in the original request refers to `handarbeit/fabrik-test-delta`, and "alpha" refers to this repo, `handarbeit/fabrik-test-gamma`.
- The existing `pkg/greeting` package in the delta repo is imported by gamma under the path implied by the original request; any required module wiring is handled by tidying dependencies.
- Exact placement and style within the existing files are left to Research and Plan.
- The `fabrik:yolo` label stays on the issue, so stages auto-advance without a human approving each one.

## Out of Scope

- Any changes to the delta repo beyond the one function and its test.
- Any behavioural changes to gamma's existing `main.go` output.
- Changes to the Fabrik engine's spawn logic itself (#803 and #1308 are being verified here, not modified).
