# Feature Specification: e2e cross-repo spawn (01:19:50)

**Feature Branch**: `fabrik/issue-3152`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "## Goal

Verify cross-repo decomposition works end-to-end. Plan should spawn a sub-issue in handarbeit/fabrik-test-delta because the work requires changes in both repos in strict order.

## What needs to change

### In handarbeit/fabrik-test-delta (the beta repo)
- Add an exported function HelloE2E202612160619501087() string to pkg/greeting/greeting.go returning the literal string \"e2e-cross-repo-spawn-20261216-061950-1087\".
- Add a test for it in pkg/greeting/greeting_test.go.

### In handarbeit/fabrik-test-gamma (this repo)
- Update main.go to call greeting.HelloE2E202612160619501087() (in addition to whatever it already does) and print the result.
- Run go mod tidy if needed.

## Constraint

Beta must land first because alpha cannot import a function that does not yet exist. Plan should emit a FABRIK_SPAWN_CHILD_BEGIN block targeting the beta repo to decompose. Use the exact function name and string literal given above verbatim — do not invent your own; a per-run-unique token is already baked into them, and this scenario's final assertion depends on that exact text landing in the beta repo.

This is an e2e regression test for #803 (on-demand spawn-target repo init) and #1308 (per-run-unique fixture token)."

## Background

This issue is an end-to-end regression scenario for cross-repo decomposition. It exercises two behaviours:

- **#803**: on-demand initialisation of a spawn-target repo, so a child issue can be created in a repo the instance has not yet worked in.
- **#1308**: a per-run-unique fixture token, so each run's final assertion can tell its own output from earlier runs.

The work spans two repos with a hard ordering dependency. The beta repo (`handarbeit/fabrik-test-delta`) must gain a new exported greeting function first. Only then can this repo (`handarbeit/fabrik-test-gamma`, the "alpha" repo) import and call it. Because of that dependency, the Plan stage is expected to decompose the work and spawn a child issue in the beta repo, rather than doing both changes from this issue.

The function name and the string literal both contain a per-run-unique token. The scenario's final assertion checks that this exact text landed in the beta repo. They must be used verbatim and never altered or invented.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Beta repo exposes the new greeting function (Priority: P1)

The beta repo gains an exported function that returns the run-unique string. It is covered by a test.

**Why this priority**: Everything else depends on it. The alpha repo cannot compile against a function that does not exist, and the scenario's final assertion inspects the beta repo for this exact text.

**Independent Test**: In the beta repo, run the greeting package tests. The new test passes and asserts the function returns `e2e-cross-repo-spawn-20261216-061950-1087`.

**Acceptance Scenarios**:

1. **Given** the beta repo's greeting package, **When** `HelloE2E202612160619501087()` is called, **Then** it returns exactly `e2e-cross-repo-spawn-20261216-061950-1087`.
2. **Given** the beta repo's greeting tests, **When** the suite runs, **Then** a test covering the new function exists and passes.
3. **Given** the beta change has merged, **When** the beta repo's greeting source is inspected, **Then** both the function name and the string literal appear verbatim.

---

### User Story 2 - Alpha repo calls the new function (Priority: P1)

After the beta change is available, this repo's `main.go` calls the new function and prints its result, in addition to its existing behaviour.

**Why this priority**: This is the half of the scenario that lives in this issue's own repo. It proves the dependency ordering held: alpha could only build after beta landed.

**Independent Test**: Build and run this repo's program. Its output includes `e2e-cross-repo-spawn-20261216-061950-1087`, and its existing output is unchanged.

**Acceptance Scenarios**:

1. **Given** the beta function is available to this repo, **When** the program runs, **Then** it prints the string returned by `greeting.HelloE2E202612160619501087()`.
2. **Given** the change is applied, **When** the program runs, **Then** its previous output is still produced.
3. **Given** the change is applied, **When** the module is built, **Then** it builds cleanly, with dependencies tidied if that was needed.

---

### User Story 3 - Work is decomposed across repos in strict order (Priority: P1)

Plan decomposes the work by spawning a child issue in the beta repo. The beta change lands before the alpha change is implemented against it.

**Why this priority**: This is the behaviour under test (#803). If decomposition does not happen, or happens in the wrong order, the scenario fails.

**Independent Test**: After Plan, a child issue exists in `handarbeit/fabrik-test-delta` describing the beta change. This issue is blocked by it until the child completes.

**Acceptance Scenarios**:

1. **Given** the Plan stage runs on this issue, **When** it completes, **Then** it emits a spawn-child block targeting `handarbeit/fabrik-test-delta`.
2. **Given** the child issue exists, **When** the pipeline progresses, **Then** this issue does not implement its alpha change until the beta change has landed.
3. **Given** the child issue's text, **When** it is read, **Then** it carries the exact function name and string literal from this spec.

---

### Edge Cases

- **Token drift**: The function name or literal is paraphrased or regenerated in the child issue or in code. The final assertion would then fail. Both must be copied exactly.
- **Wrong repo**: The beta function is added in this repo instead of the beta repo. The final assertion inspects the beta repo and would fail.
- **Order inversion**: The alpha change is implemented before the beta change lands, so alpha fails to compile against a missing function.
- **Target repo not yet initialised**: The beta repo has never been worked on by this instance. This is the on-demand initialisation case (#803) and must not block the spawn.
- **Stale tokens**: A prior run's token is left in either repo. The per-run-unique token (#1308) keeps runs distinguishable.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The beta repo (`handarbeit/fabrik-test-delta`) MUST export a function `HelloE2E202612160619501087() string` in `pkg/greeting/greeting.go`.
- **FR-002**: `HelloE2E202612160619501087()` MUST return exactly the string `e2e-cross-repo-spawn-20261216-061950-1087`.
- **FR-003**: The beta repo MUST have a test for `HelloE2E202612160619501087()` in `pkg/greeting/greeting_test.go`. It MUST assert the exact returned string and pass.
- **FR-004**: This repo's `main.go` MUST call `greeting.HelloE2E202612160619501087()` and print its result, keeping its existing behaviour.
- **FR-005**: This repo's module dependencies MUST be tidied (`go mod tidy`) if the change requires it, and the module MUST build.
- **FR-006**: The beta change MUST land before the alpha change is implemented.
- **FR-007**: The Plan stage MUST decompose this work by emitting a spawn-child block (`FABRIK_SPAWN_CHILD_BEGIN`) targeting `handarbeit/fabrik-test-delta`, not by making the beta change from this issue.
- **FR-008**: The function name `HelloE2E202612160619501087` and the string literal `e2e-cross-repo-spawn-20261216-061950-1087` MUST be used verbatim everywhere they appear (child issue, code, tests). They MUST NOT be altered, regenerated or replaced.

### Key Entities *(if applicable)*

- **Beta repo**: `handarbeit/fabrik-test-delta`. It owns the greeting package and is the spawn target.
- **Alpha repo**: `handarbeit/fabrik-test-gamma`, this issue's repo. It consumes the new greeting function from `main.go`.
- **Run-unique token**: The suffix embedded in the function name and string literal. It is fixed per run and checked by the scenario's final assertion.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: After the run, the beta repo's default branch contains `HelloE2E202612160619501087` and the literal `e2e-cross-repo-spawn-20261216-061950-1087`, and its greeting tests pass.
- **SC-002**: After the run, this repo's program output contains `e2e-cross-repo-spawn-20261216-061950-1087` and the program builds without errors.
- **SC-003**: A child issue exists in `handarbeit/fabrik-test-delta` that was spawned from this issue's Plan, and the beta change landed before the alpha change.
- **SC-004**: No occurrence of the function name or literal differs from the text in this spec by even one character.

## Assumptions

- The beta repo already has a `pkg/greeting` package with `greeting.go` and `greeting_test.go`, as the request implies.
- This repo's `main.go` can import the beta repo's greeting package under its module path. Any module version or dependency bump needed to see the new function is part of the alpha change and is handled with `go mod tidy`.
- The spawned child issue is created on a board and repo this instance can serve. Whether the spawn is allowed is the behaviour under test (#803), not something this spec changes.
- The issue carries `fabrik:yolo`, so stages advance without waiting for human approval of this spec.

## Out of Scope *(optional)*

- Any change to the beta repo beyond the single function and its test.
- Any change to this repo beyond calling and printing the new function (and tidying dependencies if needed).
- Changes to the engine's spawn, board or initialisation logic. This scenario only verifies the existing behaviour.
- Changes to the e2e scenario's assertion logic or token generation.

## Source References *(optional)*

- #803: on-demand spawn-target repo initialisation
- #1308: per-run-unique fixture token
