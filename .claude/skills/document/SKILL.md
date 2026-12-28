---
name: document
description: Phase 5 of the machine coding workflow. Use after verification is complete to produce README.md and TECHNICAL_EVALUATION_GUIDE.md by reusing private-preparation/LLD.md, IMPLEMENTATION_WALKTHROUGH.md, and ENGINEERING_REVIEW.md. Prioritizes submission-ready README, final verification, and packaging before expanding the private guide. Invoke after the verify phase reports complete or when the user asks to "write the README", "prepare the submission", or "prepare for technical evaluation".
---

# Phase 5 — Documentation, Technical Evaluation Preparation, Submission

## When to invoke
- Automatically on completion of the `verify` skill.
- When the user explicitly asks for README, submission, or technical evaluation preparation.

## Preconditions
- Application passes `go build ./...`, `go test ./...`, and driver executes.
- `private-preparation/LLD.md`, `private-preparation/IMPLEMENTATION_WALKTHROUGH.md`, and `private-preparation/ENGINEERING_REVIEW.md` exist and are current.

## Required reading
- `instructions/documentation.md` end to end.
- The actual assessment submission instructions (the user shares these).
- `private-preparation/LLD.md`, `private-preparation/IMPLEMENTATION_WALKTHROUGH.md`, `private-preparation/ENGINEERING_REVIEW.md` — primary sources; do not reconstruct information already written here.

## Priority order (from `instructions/documentation.md` §27)
Complete in this order. Do not proceed to a later step while an earlier step is incomplete.

1. README.md (submission).
2. Submission packaging per the actual assessment rules.
3. Clean-environment verification.
4. Final submission checklist.
5. TECHNICAL_EVALUATION_GUIDE.md (private; expand as time permits).

## Execution instructions

### Step 1 — README.md
Write `README.md` at the project root following `instructions/documentation.md` §2.

Source content from `private-preparation/LLD.md` (architecture, design decisions, complexity), `private-preparation/ENGINEERING_REVIEW.md` (verification results, limitations). Do not re-derive from source code what is already accurately documented.

Verify all documented commands against `private-preparation/ENGINEERING_REVIEW.md` §10 (actual run results). Only document commands that were actually executed successfully.

The ASCII architecture diagram must match the final verified implementation in LLD.md.

### Step 2 — Submission packaging
Follow the actual assessment submission instructions. Determine the required format, files, and naming conventions.

Exclude from the submission:
- `private-preparation/` directory.
- `TECHNICAL_EVALUATION_GUIDE.md`.
- Generated binaries, coverage artifacts, debug logs, agent instruction files, machine-specific paths, credentials.

Include required attribution, disclosure statements, or other assessment-mandated content.

### Step 3 — Clean-environment verification
Verify the submission builds and runs from a clean copy. Record the result. Only claim this step passed if it was actually performed.

### Step 4 — Final submission checklist
Produce the checklist from `instructions/documentation.md` §25 with actual statuses. Explicitly name any unresolved blockers.

### Step 5 — TECHNICAL_EVALUATION_GUIDE.md (private)
Write `TECHNICAL_EVALUATION_GUIDE.md` at the project root following `instructions/documentation.md` sections 3 through 20.

Reuse and reference `private-preparation/LLD.md`, `private-preparation/IMPLEMENTATION_WALKTHROUGH.md`, and `private-preparation/ENGINEERING_REVIEW.md` rather than recreating their content verbatim. The guide synthesizes them into a defensible narrative.

Parallelization: if time permits, dispatch `documentation-writer` (target: `eval-guide`) while the primary agent finalizes submission packaging.

This file must not be included in the submission package.

### Step 6 — Final delivery summary
Print a concise terminal summary:
- Application status (mandatory / optional / bonus coverage).
- Verification results.
- Deliverable locations.
- Recommended study order for TECHNICAL_EVALUATION_GUIDE.md.
- Any unresolved issues.

## Completion criteria (from `instructions/documentation.md` §28)
- Mandatory requirements satisfied and verified.
- README.md accurate; all documented commands verified.
- Submission package complies with the actual assessment rules.
- TECHNICAL_EVALUATION_GUIDE.md separated from submission.
- Significant limitations disclosed.
- private-preparation/ excluded from submission.

## Output artifacts
- `README.md` at project root (submission).
- `TECHNICAL_EVALUATION_GUIDE.md` at project root (private; excluded from submission).
- Verified submission package in the required format.
- Final delivery summary in terminal.
