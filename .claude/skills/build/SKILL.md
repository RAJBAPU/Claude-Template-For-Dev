---
name: build
description: Phase 3 of the machine coding workflow. Use after the implementation roadmap has been approved to execute parallel incremental Go development. Maintains private-preparation/IMPLEMENTATION_WALKTHROUGH.md and private-preparation/task-notes/ for all pre-task explanations and pseudocode. Keeps terminal output concise. Proceeds autonomously after roadmap approval. Invoke when the user approves the roadmap or asks to "start implementation", "build", or "code it".
---

# Phase 3 — Parallel Incremental Development

## When to invoke
- Immediately after the user approves the roadmap produced by the `plan` skill.
- When the user explicitly asks to begin implementation.

## Preconditions
- `private-preparation/LLD.md` and `private-preparation/IMPLEMENTATION_PLAN.md` exist and are approved.
- `instructions/architecture.md`, `instructions/requirement-lld.md`, `instructions/development.md` have been read.

## Required reading
- `instructions/development.md` sections 11 through 19.
- `private-preparation/LLD.md` — the authoritative architecture reference; follow it. Do not deviate without escalating.
- `private-preparation/IMPLEMENTATION_PLAN.md` — task assignments, file ownership, parallel groups.

## Execution instructions

### Step 0 — Establish shared foundations (primary agent only)
Before dispatching any parallel agent, the primary agent creates:
- `go.mod` and the package layout defined in LLD.md §Proposed Project Structure.
- Shared domain types, enums, sentinel errors, synchronization placeholders.
- Persistence and service struct skeletons with approved method signatures; bodies may be `panic("not implemented")` as temporary stubs only where the stub will be replaced by its owning task.

### Step 1 — Document pre-task explanation (mandatory before each task)
**Before writing any Go code for a task**, write the task explanation to:
- `private-preparation/IMPLEMENTATION_WALKTHROUGH.md` for sequential primary-agent tasks.
- `private-preparation/task-notes/<task-id>.md` for tasks dispatched to `go-developer` or `test-engineer` agents.

Each task explanation must contain (from `instructions/development.md` §11):
- Task objective in simple English.
- Components involved and their role.
- Important method signatures (from the approved LLD).
- Method-level pseudocode for every non-trivial method.
- Algorithms and data structures used, and why.
- Expected time and space complexity.
- Business invariants the task must preserve.
- Important edge cases.
- Verification plan (which tests will cover this task).

**Do not print full pseudocode sections in the terminal.** Print a one-line task announcement: `[T0N] Starting: <task name> → private-preparation/task-notes/T0N.md`.

### Step 2 — Dispatch and implement
- For independent tasks without shared write ownership: launch `go-developer` agents in a single message with multiple parallel tool calls.
- Each `go-developer` receives: task ID, owned files, read-only files, the content of its `task-notes/<task-id>.md`, business invariants, verification expectations.
- The primary agent implements shared-contract and integration code directly.
- `test-engineer` may be dispatched in parallel for stable, implemented components.

### Step 3 — Integrate incrementally
After each task (or parallel group) reports complete:
1. Review changed files for contract compliance.
2. `go fmt ./...`
3. `go build ./...`
4. Run targeted tests for the changed packages.
5. For concurrency-relevant integrations: `go test -race ./...`
6. Print: `[T0N] Integrated. Build: OK. Tests: OK/FAIL.`
7. Consolidate agent task notes into `private-preparation/IMPLEMENTATION_WALKTHROUGH.md` before the next parallel group starts.

Never accumulate unresolved integration failures. A failing build blocks dependent tasks.

### Step 4 — Parallel review during development (optional)
When meaningful: dispatch `engineering-reviewer` or `concurrency-reviewer` against stable components while other agents work on independent tasks. Reviewers are read-only. Report findings to the primary agent, not to `IMPLEMENTATION_WALKTHROUGH.md`.

## Autonomy
Proceed without interruption after roadmap approval. Stop only for:
- A significant requirement ambiguity.
- A necessary deviation from the approved architecture (escalate, update LLD.md, then continue).
- A blocker that cannot be resolved within reasonable bounds.

Minor implementation decisions that do not alter approved contracts are made autonomously without terminal commentary.

## Completion criteria (from `instructions/development.md` §19)
- All mandatory tasks implemented and integrated.
- `go build ./...` passes.
- Driver executes required workflows.
- Task-level tests pass.
- `private-preparation/IMPLEMENTATION_WALKTHROUGH.md` contains the walkthrough for every implemented task.
- Shared contracts and approved complexities are preserved.
- No unresolved critical integration issues.

## Handoff
On completion, print a brief summary: tasks completed, build status, test status, any deviations. Then invoke `verify`.
