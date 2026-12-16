# Feature Specification: e2e cross-repo spawn

**Feature Branch**: `fabrik/issue-3410`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description (verbatim original request, quoted below):

> ## Goal
>
> Verify cross-repo decomposition works end-to-end. Plan should spawn a sub-issue in handarbeit/fabrik-test-delta because the work requires changes in both repos in strict order.
>
> ## What needs to change
>
> ### In handarbeit/fabrik-test-delta (the beta repo)
> - Add an exported function HelloE2E202612161257410253() string to pkg/greeting/greeting.go returning the literal string "e2e-cross-repo-spawn-20261216-125741-0253".
> - Add a test for it in pkg/greeting/greeting_test.go.
>
> ### In handarbeit/fabrik-test-gamma (this repo)
> - Update main.go to call greeting.HelloE2E202612161257410253() (in addition to whatever it already does) and print the result.
> - Run go mod tidy if needed.
>
> ## Constraint
>
> Beta must land first because alpha cannot import a function that does not yet exist. Plan should emit a FABRIK_SPAWN_CHILD_BEGIN block targeting the beta repo to decompose. Use the exact function name and string literal given above verbatim — do not invent your own; a per-run-unique token is already baked into them, and this scenario's final assertion depends on that exact text landing in the beta repo.
>
> This is an e2e regression test for #803 (on-demand spawn-target repo init) and #1308 (per-run-unique fixture token).
>
> ## Labels
>
> fabrik:yolo

## Background

This issue is an end-to-end regression scenario for cross-repo decomposition. A single piece of work needs changes in two repositories, and the changes must land in a strict order. The dependent repo (`handarbeit/fabrik-test-gamma`, called "alpha" in the original text, which is this repo) cannot import a function until the providing repo (`handarbeit/fabrik-test-delta`, called "beta") has it. Planning is therefore expected to split the work and spawn a sub-issue in the providing repo.

The scenario guards two earlier behaviours:
- #803: on-demand initialisation of a spawn-target repo.
- #1308: a per-run-unique fixture token. The function name and string literal below already contain that token, so the final assertion can tell this run's change from any other run's.

The token-bearing names are fixed by the scenario. They must be used exactly as given, never renamed or regenerated.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Providing repo gains the greeting function (Priority: P1)

The providing repo (`handarbeit/fabrik-test-delta`) gets a new exported greeting function that returns this run's unique token string, with a test covering it. This is the work that has to land first.

**Why this priority**: The dependent repo cannot compile against a function that does not exist. The scenario's final assertion also checks that this exact text appears in the providing repo.

**Independent Test**: In the providing repo, the new function exists and its test passes. The function returns exactly `e2e-cross-repo-spawn-20261216-125741-0253`.

**Acceptance Scenarios**:

1. **Given** the providing repo's greeting package, **When** `HelloE2E202612161257410253()` is called, **Then** it returns the literal string `e2e-cross-repo-spawn-20261216-125741-0253`.
2. **Given** the providing repo's greeting test file, **When** the repo's tests run, **Then** a test for `HelloE2E202612161257410253` exists and passes.

---

### User Story 2 - This repo consumes the new function (Priority: P2)

This repo's `main.go` calls `greeting.HelloE2E202612161257410253()` from the providing repo and prints the result, in addition to what it already does.

**Why this priority**: It completes the cross-repo change, but it depends on User Story 1 landing first.

**Independent Test**: With the providing repo's change available, this repo builds. Running it prints the token string, and its existing output is unchanged.

**Acceptance Scenarios**:

1. **Given** the providing repo's change has landed, **When** this repo is built, **Then** the build succeeds and the module dependencies are consistent (`go mod tidy` was run if it was needed).
2. **Given** the built program, **When** it runs, **Then** its existing output is preserved and `e2e-cross-repo-spawn-20261216-125741-0253` is also printed.

---

### User Story 3 - Planning decomposes the work across repos in order (Priority: P1)

Planning for this issue emits a `FABRIK_SPAWN_CHILD_BEGIN` block that targets the providing repo (`handarbeit/fabrik-test-delta`). The providing-repo work becomes a spawned sub-issue, and this repo's work is blocked until it is done.

**Why this priority**: This is what the scenario exists to exercise. It is the cross-repo spawn and ordering behaviour behind #803 and #1308.

**Independent Test**: After Plan, a child issue exists in the providing repo. It carries the providing-repo work with the exact names above, and the parent is blocked on it.

**Acceptance Scenarios**:

1. **Given** this issue reaches Plan, **When** Plan completes, **Then** its output contains a spawn block targeting `handarbeit/fabrik-test-delta`.
2. **Given** the spawn block, **When** the engine processes it, **Then** a child issue is created in the providing repo and this issue is blocked on it.
3. **Given** the child issue, **When** it is specified and implemented, **Then** it uses the exact function name and string literal from this spec, not invented ones.

---

### Edge Cases

- The providing repo may not yet be initialised for spawned work (#803). The spawn must still succeed on demand.
- Names or the literal altered, regenerated or shortened anywhere in the chain (spawn block, child issue, implementation) would break the final assertion. They must stay verbatim end to end.
- If this repo's change were attempted before the providing repo's change landed, it would not compile. The ordering must prevent that.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The providing repo (`handarbeit/fabrik-test-delta`) MUST expose an exported function `HelloE2E202612161257410253() string` in its `pkg/greeting` package (file `pkg/greeting/greeting.go`).
- **FR-002**: `HelloE2E202612161257410253()` MUST return exactly the literal `e2e-cross-repo-spawn-20261216-125741-0253`.
- **FR-003**: The providing repo MUST include a test for `HelloE2E202612161257410253` in `pkg/greeting/greeting_test.go`, and it MUST pass.
- **FR-004**: This repo's `main.go` MUST call `greeting.HelloE2E202612161257410253()` and print the returned value, while keeping its existing behaviour.
- **FR-005**: Module dependency metadata in this repo MUST be consistent after the change (`go mod tidy` run if needed).
- **FR-006**: The providing repo's change MUST land before this repo's change. This repo's work MUST NOT be merged or built against a providing repo that lacks the function.
- **FR-007**: Planning MUST decompose the work by emitting a `FABRIK_SPAWN_CHILD_BEGIN` block that targets `handarbeit/fabrik-test-delta`.
- **FR-008**: The function name `HelloE2E202612161257410253` and the literal `e2e-cross-repo-spawn-20261216-125741-0253` MUST be used verbatim everywhere they appear. They MUST NOT be invented, altered or regenerated.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A child issue targeting `handarbeit/fabrik-test-delta` exists after Plan, and this issue is blocked on it until it is done.
- **SC-002**: After the run, the exact text `e2e-cross-repo-spawn-20261216-125741-0253` is present in the providing repo's `pkg/greeting` package, and the scenario's final assertion on that text passes.
- **SC-003**: The providing repo's tests pass, including the new test.
- **SC-004**: This repo builds against the providing repo's change, and running it prints `e2e-cross-repo-spawn-20261216-125741-0253`.
- **SC-005**: The providing repo's change lands before this repo's change in every run.

## Assumptions

- The repo called "alpha" in the original text is this repo (`handarbeit/fabrik-test-gamma`). The repo called "beta" is `handarbeit/fabrik-test-delta`.
- This repo already has a `main.go` that imports the providing repo's `pkg/greeting` package, or can import it once the function exists. The how is for Research and Plan to determine.
- The `fabrik:yolo` label means the pipeline advances through stages without waiting for human approval of this spec.
- The scenario is a test fixture. The printed output and function have no product meaning beyond carrying the unique token.

## Out of Scope *(optional)*

- Any change to the greeting package's existing functions or to this repo's existing behaviour beyond the added call and print.
- Changes to the engine's spawn mechanism itself. This issue only exercises it.
- Cleanup of fixture repos or tokens after the run.
- Any repo other than `handarbeit/fabrik-test-gamma` and `handarbeit/fabrik-test-delta`.
