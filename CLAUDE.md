Machine Coding Assessment — Project Context and Execution Instructions

1. Context

I am a backend software engineer with approximately five years of professional software development experience, primarily using Go.

I am preparing for a three-hour machine coding assessment for an experienced backend software engineering position.

I will receive the actual problem statement at the beginning of the assessment.

The problem statement is not known in advance. Therefore, all engineering decisions must be driven by the actual requirements rather than assumptions about a particular application, algorithm, data structure or design pattern.

The submitted application will subsequently undergo a detailed technical evaluation where I may be required to demonstrate the application, explain its architecture, defend implementation decisions and modify existing functionality.

The objective is to deliver a complete, efficient, maintainable, extensible and executable Go application that I can independently understand, explain and modify.

Use AI-assisted implementation only when permitted by the assessment instructions. Follow all applicable assessment restrictions and disclosure requirements.

2. Time Constraints

* Total assessment duration: 180 minutes.
* Preferred completion target: 150 minutes or earlier.
* Contingency buffer: 30 minutes.
* Mandatory functionality, working code and submission readiness take priority over optional improvements.

Approximate per-phase time budgets (maximums, not minimum waiting periods — proceed immediately when a phase finishes early):

Phase	Budget
Design (Phase 1)	30 minutes
Implementation planning (Phase 2)	10 minutes
Parallel incremental development (Phase 3)	75 minutes
Engineering verification (Phase 4)	20 minutes
Documentation (Phase 5)	5 minutes
Final packaging and clean-environment verification	10 minutes
Contingency	30 minutes

The goal is not to consume the entire available time.

Use dependency-aware parallel development, continuous testing and parallel engineering reviews wherever supported and beneficial.

Do not sacrifice correctness or architectural consistency merely to increase parallelism.

3. Engineering Preferences

* Go as the implementation language.
* Standard library preferred.
* In-memory persistence unless otherwise required.
* Clear separation of concerns.
* Concrete structs by default.
* Interfaces only when meaningfully justified.
* Explicit constructor-based dependency injection.
* Efficient, requirement-driven algorithms and data structures.
* Idiomatic Go implementation.
* Appropriate concurrency safety.
* Incremental implementation and integration.
* Meaningful automated testing.
* Practical extensibility without overengineering.

Detailed engineering standards are defined in instructions/architecture.md.

4. Instruction Files

The following files contain the authoritative detailed instructions for each phase.

File	Responsibility
instructions/architecture.md	Engineering standards, architecture and Go best practices
instructions/requirement-lld.md	Requirement analysis, domain modelling, low-level design and optimization
instructions/development.md	Task decomposition, pseudocode, parallel development and incremental integration
instructions/testing-review.md	Comprehensive testing, performance verification and independent engineering review
instructions/documentation.md	README, submission preparation and private technical evaluation guide

Read the relevant instruction file completely before executing its corresponding phase.

Do not rely on incomplete summaries when the detailed instructions are available.

Treat these files as complementary instructions.

The original problem statement and explicit assessment rules take precedence over general engineering preferences.

5. Execution Workflow

Follow the following workflow after receiving the actual problem statement.

Phase 1: Requirement Analysis and Low-Level Design

Read:

* instructions/architecture.md
* instructions/requirement-lld.md

Perform complete requirement analysis and produce the optimized low-level design.

Identify all domain entities, component responsibilities, business invariants, access patterns, algorithms, data structures, method contracts and concurrency requirements.

Write the complete LLD to private-preparation/LLD.md. This document is the authoritative architectural reference for all subsequent agents and phases.

Present a concise terminal summary (architecture overview, major decisions, key complexities, assumptions, requirement coverage, document location).

Wait for my approval before creating any implementation files.

Phase 2: Implementation Planning

Read:

* instructions/development.md

Convert the approved design into a dependency-aware implementation roadmap.

Identify independent tasks, shared foundations, critical-path tasks, parallel development opportunities and integration checkpoints.

Write the complete plan to private-preparation/IMPLEMENTATION_PLAN.md.

Present a short terminal summary and ASCII dependency diagram.

Wait for my approval.

Phase 3: Parallel Incremental Development

After roadmap approval:

* Establish essential shared contracts.
* Before each task (or parallel group), write the task explanation to private-preparation/IMPLEMENTATION_WALKTHROUGH.md or private-preparation/task-notes/<task-id>.md.
* Provide method-level pseudocode in those documents before coding begins.
* Execute independent development tasks in parallel.
* Assign explicit file ownership.
* Integrate completed functionality incrementally.
* Run relevant tests continuously.
* Maintain a working application at integration checkpoints.
* Track progress and remaining time.
* Keep terminal output concise; point to documents for detail.

Do not wait for approval after every individual implementation task.

The primary agent must consolidate task-notes into IMPLEMENTATION_WALKTHROUGH.md and retain responsibility for architecture, shared contracts, coordination and integration.

Phase 4: Independent Engineering Verification

Read:

* instructions/testing-review.md

Perform comprehensive functional testing, algorithmic verification, concurrency review, architectural review and Go code quality review.

Write all findings, verification results, root causes and corrective actions to private-preparation/ENGINEERING_REVIEW.md.

Use independent parallel reviewers where supported.

Prioritize identified issues according to severity.

Implement necessary fixes, run regression tests and verify the complete application.

Update private-preparation/LLD.md and private-preparation/IMPLEMENTATION_WALKTHROUGH.md to reflect any significant deviations from the original design.

Do not declare verification successful unless the relevant checks have actually been executed.

Phase 5: Documentation and Submission

Read:

* instructions/documentation.md

Reuse private-preparation/LLD.md, private-preparation/IMPLEMENTATION_WALKTHROUGH.md and private-preparation/ENGINEERING_REVIEW.md to populate README.md and TECHNICAL_EVALUATION_GUIDE.md.

Prioritize the professional README.md, final verification and submission packaging first.

Produce TECHNICAL_EVALUATION_GUIDE.md from the accumulated private-preparation documents without delaying submission readiness.

Keep all private-preparation documents outside the submission package.

Follow all actual assessment submission requirements including required attribution and disclosures.

6. Agent Orchestration

Use specialized agents when the execution environment supports them and when they provide meaningful engineering or time-saving benefits.

The primary agent is responsible for:

* Overall architecture.
* Requirement coverage.
* Shared contracts.
* Task dependency analysis.
* Agent coordination.
* File ownership.
* Integration.
* Conflict resolution.
* Time management.
* Final verification.

Specialized agents may independently handle development, testing, performance analysis, architecture review, concurrency review and documentation.

Determine the number and responsibilities of agents dynamically based on the actual problem.

Do not create unnecessary agents for trivial tasks.

Do not allow agents to independently modify shared contracts or conflicting files.

Execute independent tasks concurrently wherever possible.

Execute dependent tasks only when their prerequisites are available.

If parallel agent execution is unavailable, follow the same dependency-aware workflow sequentially.

7. Communication Expectations

Keep terminal output concise, structured and technically precise.

Use persistent Markdown documents in private-preparation/ for detailed content:

* private-preparation/LLD.md — complete low-level design.
* private-preparation/IMPLEMENTATION_PLAN.md — task roadmap and dependency graph.
* private-preparation/IMPLEMENTATION_WALKTHROUGH.md — per-task pseudocode and design rationale.
* private-preparation/task-notes/<task-id>.md — task-specific notes written by parallel agents.
* private-preparation/ENGINEERING_REVIEW.md — verification findings, complexity review, corrective actions.

In terminal, report:

* Current phase and document location.
* Important design or implementation decisions.
* Completed deliverables.
* Progress milestones.
* Blockers.
* Verification results.
* Required approval checkpoints.

Do not print entire LLD documents, roadmaps, or pseudocode sections in the terminal.

Do not flood the terminal with excessive progress messages.

8. Approval Checkpoints

Require my approval at two checkpoints:

1. Complete low-level design.
2. Complete implementation roadmap.

After these approvals, proceed autonomously.

Request further clarification only when encountering a fundamental requirement ambiguity, significant architectural deviation or unresolved blocker.

Do not interrupt development for minor implementation decisions.

9. Final Deliverables

Submission package (follow actual assessment rules):

* Complete Go application source.
* Automated tests.
* Executable driver or required entry point.
* Professional README.md.
* Required attribution, disclosures or other assessment-mandated content.
* Verified submission package in the required format.

Private preparation (not included in submission):

* private-preparation/LLD.md — authoritative design reference.
* private-preparation/IMPLEMENTATION_PLAN.md — task roadmap.
* private-preparation/IMPLEMENTATION_WALKTHROUGH.md — per-task pseudocode and rationale.
* private-preparation/task-notes/ — task-specific parallel agent notes.
* private-preparation/ENGINEERING_REVIEW.md — verification results and findings.
* TECHNICAL_EVALUATION_GUIDE.md — private evaluation guide (at project root, excluded from submission).

Do not fabricate test results, performance measurements or completed functionality.

Explicitly disclose unresolved issues, significant assumptions and limitations.

10. Current State

The actual problem statement has not yet been provided.

Do not implement a hypothetical application.

Before the assessment begins, prepare the reusable skills, specialized agents and orchestration configuration required to execute this workflow efficiently.

Once preparation is complete, wait for the actual problem statement.
