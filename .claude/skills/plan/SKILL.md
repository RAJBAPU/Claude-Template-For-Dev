---
name: plan
description: Phase 2 of the machine coding workflow. Use after the LLD has been approved to convert private-preparation/LLD.md into a dependency-aware implementation plan written to private-preparation/IMPLEMENTATION_PLAN.md. Prints only a short terminal summary and ASCII dependency diagram. Stops at the roadmap approval checkpoint. Invoke when the user approves the LLD or asks to "produce the roadmap", "plan the implementation", or "decompose the work".
---

# Phase 2 — Implementation Roadmap

## When to invoke
- Immediately after the user approves the LLD produced by the `design` skill.
- When the user explicitly asks for an implementation roadmap or task decomposition.

## Preconditions
- `private-preparation/LLD.md` exists and has been approved.
- `instructions/architecture.md` and `instructions/requirement-lld.md` have been read during Phase 1.

## Required reading
- `instructions/development.md` sections 2 through 10 (time allocation, roadmap structure, dependency analysis, parallel strategy, primary-agent responsibilities, shared contracts, file ownership, agent task instructions, roadmap approval).
- `private-preparation/LLD.md` — do not duplicate its content; reference it by section.

## Execution instructions

### Step 1 — Create the persistent plan document
Create `private-preparation/IMPLEMENTATION_PLAN.md`.

The document must contain, in order:

1. **Task table**: Task ID | Functionality | Requirements covered | Files owned | Dependencies | Parallel group | Estimated effort.
2. **ASCII dependency graph**: critical path, independent tasks, integration checkpoints, approval-free zone (after roadmap approval).
3. **Shared foundations list**: domain types, package layout, error contracts, synchronization boundaries — primary-agent owned, written before any parallel work begins.
4. **File ownership map**: for each parallel group, list write-owned files, read-only files, and files requiring primary-agent coordination.
5. **Agent dispatch plan**: which `go-developer` and `test-engineer` instances will be spawned, with what task scope and file ownership. (Do not spawn them yet.)
6. **Integration checkpoints**: which tasks trigger `go build ./...`, `go test ./...`, and `go test -race ./...`.
7. **Time budget**: planned time per parallel group, against the Phase 3 budget of 75 minutes from `instructions/development.md` §2.

Do not duplicate architectural detail from `private-preparation/LLD.md`. Reference it by section (e.g., "see LLD §7 — Persistence Design").

### Step 2 — Print the terminal summary
Print:
- ASCII dependency diagram (the same one written to the document).
- Task count, parallel group count, critical-path task count.
- Shared foundation tasks and their estimated effort.
- Phase 3 time budget allocation.
- Document location: `private-preparation/IMPLEMENTATION_PLAN.md`.

**Do not print the full plan in the terminal.**

## Hard stop — approval checkpoint
After printing the terminal summary, **stop and wait for the user's approval**. Do not write any Go source files, do not invoke `build`, and do not dispatch agents until approved. If changes are requested, update `private-preparation/IMPLEMENTATION_PLAN.md` and re-print the summary.

## Completion criteria
- `private-preparation/IMPLEMENTATION_PLAN.md` exists with all seven sections.
- Every mandatory requirement maps to at least one task.
- Dependency graph is acyclic.
- No two parallel tasks share write ownership of the same file.
- Shared contracts and owned files are listed.
- User has approved.

## Output artifacts
- `private-preparation/IMPLEMENTATION_PLAN.md` (created).
- Concise terminal summary with ASCII dependency diagram.
- No Go source files.
