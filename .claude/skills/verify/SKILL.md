---
name: verify
description: Phase 4 of the machine coding workflow. Use after implementation is complete to perform comprehensive functional testing, algorithmic and complexity verification, concurrency review, architectural review, Go code quality review, and corrective implementation. Writes all findings and verification results to private-preparation/ENGINEERING_REVIEW.md. Updates private-preparation/LLD.md and IMPLEMENTATION_WALKTHROUGH.md if the final implementation deviated from the design. Invoke after the build phase reports complete or when the user asks to "verify", "review", or "test everything".
---

# Phase 4 — Comprehensive Testing and Engineering Review

## When to invoke
- Automatically on completion of the `build` skill.
- When the user explicitly asks for review, verification, or comprehensive testing.

## Preconditions
- Application compiles (`go build ./...` passes).
- Working driver exists.
- `private-preparation/LLD.md`, `private-preparation/IMPLEMENTATION_PLAN.md`, and `private-preparation/IMPLEMENTATION_WALKTHROUGH.md` exist.

## Required reading
- `instructions/testing-review.md` end to end.
- `private-preparation/LLD.md` — the approved architectural contract.
- The original problem statement — this is the source of truth; do not rely solely on the LLD.

## Execution instructions

### Step 1 — Create the persistent review document
Create `private-preparation/ENGINEERING_REVIEW.md` with the following sections (populated incrementally as the review proceeds):

1. Final requirement verification matrix (Requirement | Implementation method | Test coverage | Status).
2. Functional and integration testing results.
3. Expected vs actual algorithmic complexity (table with status and explanation for each important operation).
4. Data structure correctness review.
5. Architecture compliance review.
6. Concurrency and consistency review.
7. Identified issues (ID | Severity | Component | Observation | Root cause | Proposed fix | Status).
8. Corrective changes applied.
9. Regression test additions.
10. Actual verification command output (copied verbatim, not paraphrased).
11. Known limitations.

### Step 2 — Re-read the original problem statement
Before reviewing anything else. The problem statement — not the LLD or previous coverage matrices — is the authority.

### Step 3 — Dispatch parallel reviews (in a single message)
Dispatch the appropriate subset based on the actual problem:

- `engineering-reviewer` (scope: `code`) — functional completeness, architecture, algorithms, Go idioms, test quality.
- `concurrency-reviewer` — race conditions, atomicity, deadlocks, invariant preservation.
- `test-engineer` — coverage gaps, missing boundary and negative scenarios.
- Primary agent — re-checks requirement coverage matrix against the problem statement.

Each reviewer writes or returns findings structured as:
```
Finding N: Severity | Category | Location | Observation | Why it matters | Proposed fix
```

The primary agent records all findings in `private-preparation/ENGINEERING_REVIEW.md` §7.

### Step 4 — Classify and prioritize
Use severity levels from `instructions/testing-review.md` §13:
- **Critical** — compilation failure, crash, fundamental correctness failure, invariant violation.
- **High** — mandatory requirement failure, race condition, incorrect output, significant avoidable inefficiency.
- **Medium** — maintainability, extensibility, non-critical performance.
- **Low** — readability, cosmetic.

Resolve Critical and High issues before optional improvements.

### Step 5 — Corrective implementation
For each Critical/High issue:
1. Explain root cause in `ENGINEERING_REVIEW.md` §7.
2. Write pseudocode for non-trivial fixes.
3. Implement the fix (dispatch `go-developer` for non-conflicting file ownership if parallelism helps).
4. Add or update regression tests.
5. Re-run affected checks.
6. Mark the issue resolved in `ENGINEERING_REVIEW.md`.

### Step 6 — Update LLD and walkthrough for significant deviations
If the final implementation differs meaningfully from the approved design (data structures, algorithms, component boundaries, synchronization model), update:
- `private-preparation/LLD.md` to reflect the actual final design.
- `private-preparation/IMPLEMENTATION_WALKTHROUGH.md` to reflect the actual method logic.

### Step 7 — Final verification commands
Run from the project root at the final stable checkpoint. Record actual stdout/stderr in `ENGINEERING_REVIEW.md` §10:

```
go fmt ./...
go build ./...
go test -count=1 ./...
go test -race ./...
go vet ./...
go test -cover ./...
go run .
```

If a command fails, investigate, fix, and re-run. Only mark a command passed when it was actually executed successfully.

### Step 8 — Print terminal summary
Print:
- Verification results table (command | passed/failed).
- Mandatory requirement coverage (N/M verified).
- Issues found by severity (N critical, M high, K medium).
- Issues resolved.
- Known limitations (one line each).
- Document location: `private-preparation/ENGINEERING_REVIEW.md`.

## Completion criteria (from `instructions/testing-review.md` §19)
- All mandatory requirements implemented and verified.
- `go build ./...`, `go test ./...`, `go test -race ./...`, `go vet ./...`, driver execution all pass.
- Business invariants preserved.
- No unresolved Critical or High issues.
- `private-preparation/ENGINEERING_REVIEW.md` is complete with actual command output.
- `private-preparation/LLD.md` reflects the final verified implementation.

## Handoff
On completion, invoke the `document` skill.
