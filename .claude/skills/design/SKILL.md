---
name: design
description: Phase 1 of the machine coding workflow. Use after receiving the problem statement to produce the complete low-level design. Writes the full LLD to private-preparation/LLD.md and prints only a concise terminal summary. Stops at the LLD approval checkpoint. Invoke when the user provides a problem statement or asks to "begin design", "do requirement analysis", or "produce the LLD".
---

# Phase 1 — Requirement Analysis and Low-Level Design

## When to invoke
- Immediately after the user shares the problem statement.
- When the user explicitly asks for requirement analysis, LLD, or design.

## Required reading (read fully before producing the design)
1. `instructions/architecture.md` — engineering standards, Go idioms, algorithmic philosophy, concurrency, extensibility.
2. `instructions/requirement-lld.md` — the authoritative procedure for this phase. The required output ordering is in section 18.

## Inputs expected
- Complete problem statement (text, examples, constraints, sample I/O, bonus sections).
- Any explicit assessment rules (allowed libraries, submission format, disclosure requirements).

## Execution instructions

### Step 1 — Create the persistent LLD document
Create `private-preparation/LLD.md` (create the directory if it does not exist).

The document must contain two parts in this order:

**Part A — Executive Design Summary** (concise; this is what a quick reviewer reads first)
- Application objective.
- Architecture approach (layer diagram).
- Core domain entities and key relationships.
- Selected data structures and their justification.
- Key algorithmic complexity claims.
- Concurrency strategy.
- Significant assumptions.
- Requirement coverage count (N mandatory, M optional, K bonus).

**Part B — Detailed LLD** following section 18 of `instructions/requirement-lld.md` exactly:
functional requirements (FR-XX), business rules, edge cases, entities, relationships, state transitions, identifier management, access pattern table, data-structure decision table (with alternatives), persistence component designs, service designs and method contracts, interface justifications, concurrency and consistency design, ASCII architecture diagram, end-to-end execution flows per mandatory requirement, consolidated complexity table, architectural decisions table, extensibility analysis, proposed project structure, requirement coverage matrix, design review notes and unresolved assumptions.

Only Go-style struct definitions and method signatures are permitted. No method bodies.

### Step 2 — Parallel LLD review (optional, only if it saves wall-clock time)
Before presenting the terminal summary, dispatch `engineering-reviewer` (scope: `lld`) and, when concurrency is relevant, `concurrency-reviewer`. Both are read-only. Consolidate their findings and address significant issues by updating `private-preparation/LLD.md`.

### Step 3 — Print the terminal summary
Print a concise summary containing:
- Architecture diagram (ASCII, brief).
- 3–5 major design decisions with one-line justifications.
- Key complexity claims (table, important operations only).
- Assumption count and the most impactful ones.
- Requirement coverage: N mandatory / M optional / K bonus.
- Document location: `private-preparation/LLD.md`.

**Do not print the full LLD in the terminal.**

## Hard stop — approval checkpoint
After printing the terminal summary, **stop and wait for the user's explicit approval**. Do not create source files, do not invoke `plan`. If the user requests changes, update `private-preparation/LLD.md` and re-print the summary.

## LLD.md as authoritative reference
Once approved, `private-preparation/LLD.md` is the architectural contract for all subsequent agents and phases. No agent may independently modify it during Phases 2–3. The primary agent updates it during Phase 4 if the final implementation deviates significantly from the design.

## Completion criteria
- `private-preparation/LLD.md` exists and contains Parts A and B.
- Every mandatory requirement maps to a component in the coverage matrix.
- Access pattern analysis and complexity analysis are explicit.
- Assumptions are disclosed.
- User has approved.

## Output artifacts
- `private-preparation/LLD.md` (created).
- Concise terminal summary.
- No Go source files.
