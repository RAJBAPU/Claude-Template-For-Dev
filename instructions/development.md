PART 3: TASK DECOMPOSITION, PARALLEL DEVELOPMENT AND INCREMENTAL IMPLEMENTATION

1. Objective

After the low-level design is approved, transform it into a complete, executable and tested application.

Do not attempt to implement the entire application as one large coding task.

Break implementation into manageable tasks, identify their dependencies and execute independent tasks in parallel wherever possible.

Maintain incremental integration and continuous verification throughout development.

The implementation process must allow me to understand:

* What functionality is being implemented.
* Why it is being implemented.
* Which components are involved.
* How the business logic works.
* Which algorithms and data structures are used.
* What the expected complexity is.
* How the functionality integrates with the remaining application.

Provide simple English explanations and pseudocode before implementing non-trivial functionality.

2. Time Management

Target complete implementation, testing and submission readiness within 150 minutes.

The total hard deadline is 180 minutes.

Use the following approximate time allocation:

Phase	Duration
Requirement analysis	10 minutes
Low-level design	20 minutes
Task decomposition and shared contracts	10 minutes
Parallel incremental development	60 minutes
Integration and remaining functionality	15 minutes
Parallel testing and engineering review	20 minutes
Fixes and final verification	10 minutes
Documentation and submission preparation	5 minutes
Contingency buffer	30 minutes

These are planning targets, not rigid execution limits.

Adjust based on actual problem complexity, available agent capabilities and remaining time.

If the application can be completed earlier, do not unnecessarily consume the remaining time.

Use additional time for meaningful verification and improvements.

3. Implementation Roadmap

Before creating implementation files, convert the approved LLD into a dependency-aware implementation roadmap.

Identify all tasks required to implement the application.

Assign unique identifiers:

* T01
* T02
* T03

For each task, provide:

* Task name.
* Functionality being implemented.
* Requirements covered.
* Components involved.
* Files to create or modify.
* Dependencies.
* Expected deliverables.
* Estimated implementation effort.
* Relevant tests.
* Whether it can execute independently.

Use a roadmap table:

Task	Functionality	Requirements	Dependencies	Files	Parallel Group	Estimated Effort

Ensure every mandatory requirement maps to at least one implementation task.

Do not create tasks solely around architectural layers when functional capabilities can be implemented and verified independently.

Prefer a hybrid implementation approach:

1. Establish essential shared foundations.
2. Implement independent functional capabilities.
3. Integrate dependent workflows.
4. Complete application-wide functionality.
5. Verify the complete system.

4. Task Dependency Analysis

Construct a task dependency graph.

Identify:

* Tasks without dependencies.
* Tasks that depend on shared foundations.
* Tasks that depend on other functional components.
* Tasks that can execute simultaneously.
* Tasks that require sequential execution.
* Integration points.
* The critical path to completing mandatory functionality.

Provide a concise ASCII dependency diagram.

Do not execute tasks sequentially merely because they appear in a numbered checklist.

The dependency graph must determine execution order.

When a task becomes ready and resources are available, begin it without waiting for unrelated tasks to complete.

Do not introduce unnecessary synchronization barriers between development groups.

5. Parallel Development Strategy

Use multiple development agents or subagents when supported by the execution environment.

Parallel development is preferred wherever it provides meaningful time savings without compromising architectural consistency.

Do not assume a fixed number of agents.

Determine the appropriate number dynamically based on:

* Problem complexity.
* Number of independent tasks.
* Shared dependencies.
* File ownership.
* Available execution capabilities.
* Coordination overhead.
* Remaining time.

For a small application, excessive parallelism may be counterproductive.

For a larger application with independent functional components, use parallel development aggressively but safely.

If parallel subagents are unavailable, use the same dependency-aware roadmap and implement tasks sequentially in critical-path order.

Do not claim parallel execution occurred unless it actually occurred.

6. Primary Agent Responsibilities

The primary agent owns the overall implementation.

Responsibilities include:

* Maintaining the approved architecture.
* Finalizing shared contracts.
* Creating the implementation roadmap.
* Identifying task dependencies.
* Assigning work.
* Managing file ownership.
* Coordinating development agents.
* Reviewing completed work.
* Integrating components.
* Resolving conflicts.
* Maintaining requirement coverage.
* Monitoring progress.
* Managing remaining time.
* Running integrated verification.

Development agents must not independently redesign the application.

The primary agent remains accountable for the final integrated solution.

7. Shared Foundations and Contracts

Before dispatching parallel development tasks, finalize the contracts required by those tasks.

Shared contracts may include:

* Domain entities.
* Shared types.
* State definitions.
* Entity relationships.
* Service method signatures.
* Persistence method signatures.
* Error contracts.
* Business invariants.
* Dependency direction.
* Synchronization boundaries.
* Ownership rules.
* Package structure.

Implement essential shared foundations before dependent development begins.

Do not create unnecessary interfaces or placeholder abstractions merely to facilitate parallel development.

Ensure all agents receive the same approved definitions.

Shared contracts must not be independently modified by multiple agents.

If a contract requires modification, the primary agent must coordinate the change and update affected tasks.

8. File Ownership and Conflict Prevention

Assign explicit file ownership for parallel tasks.

Each development agent must know:

* Which files it owns.
* Which files it may create.
* Which shared files are read-only.
* Which contracts it must follow.
* Which dependencies are available.
* Which changes require coordination.

Do not allow multiple agents to simultaneously modify the same file unless the execution environment provides a safe and explicitly coordinated mechanism.

Avoid conflicting:

* Domain definitions.
* Method signatures.
* Package names.
* Error types.
* Business rules.
* Synchronization decisions.
* Supporting storage structures.

Use isolated workspaces or branches when supported and useful.

Do not introduce unnecessary version-control complexity when simple non-overlapping file ownership is sufficient.

The primary agent must review and integrate changes safely.

9. Agent Task Instructions

For every delegated task, provide the agent with:

* Relevant original requirements.
* Approved architectural decisions.
* Task objective.
* Required method contracts.
* Expected behavior.
* Relevant business invariants.
* Required complexity.
* Owned files.
* Available dependencies.
* Relevant edge cases.
* Testing expectations.
* Explicit scope boundaries.

Agents must:

* Follow the approved design.
* Implement only assigned functionality.
* Avoid unrelated refactoring.
* Avoid changing shared contracts independently.
* Use idiomatic Go.
* Preserve required complexity.
* Write relevant tests.
* Report implementation status accurately.
* Report blockers immediately.
* Explain any necessary design deviations.

Agents should return a concise implementation summary, changed files, verification results and unresolved issues.

10. Implementation Roadmap Approval

Present the complete implementation roadmap and parallel execution plan before starting implementation.

Explain:

* Which foundations will be established first.
* Which tasks will execute in parallel.
* Which tasks require sequential execution.
* Which agents will own which components.
* How integration will occur.
* How testing will occur.
* What the expected completion path is.

Wait for my approval of the overall roadmap.

After approval, proceed autonomously.

Do not request approval after every individual task.

Stop for clarification only when encountering:

* A significant requirement ambiguity.
* A necessary architectural change.
* A conflicting business rule.
* A blocker that cannot reasonably be resolved.
* A significant deviation from the approved design.

11. Pre-Implementation Explanation and Pseudocode

Before implementing each task or dispatching a parallel development group, explain the intended functionality.

This explanation is mandatory.

The purpose is to allow me to understand the implementation without reading the complete Go source code.

For every task, provide the following sections.

11.1 Task Objective

Explain in simple English:

* What functionality is being implemented.
* Why it is required.
* What the expected result is.

Avoid unnecessary technical jargon.

11.2 Components Involved

Identify:

* Domain entities.
* Services.
* Persistence components.
* Other relevant components.
* Files.
* Important methods.

Explain each component’s responsibility within the task.

11.3 Method-Level Pseudocode

Provide pseudocode for every important non-trivial method.

Pseudocode must explain the actual intended implementation logic.

Include relevant:

* Input handling.
* Validation.
* Data retrieval.
* Algorithmic steps.
* Business decisions.
* State changes.
* Error conditions.
* Supporting structure updates.
* Synchronization boundaries.
* Returned results.

Use simple language.

A general pseudocode format is:

Operation(input):
    Validate the input.
    Retrieve the required information.
    If a required entity does not exist:
        Return an appropriate error.
    Verify the relevant business rules.
    Execute the selected algorithm.
    Apply the required state changes atomically,
    when atomicity is necessary.
    Update related storage structures.
    Return the expected result.

Adapt the pseudocode to the actual operation.

Do not merely repeat the method name or describe functionality at an excessively high level.

The pseudocode must be sufficiently detailed to explain how the implementation works.

11.4 Algorithms and Data Structures

Explain:

* Which structures the task accesses.
* Which algorithms it executes.
* Why the selected approach is appropriate.
* How information is retrieved and updated.
* Expected time complexity.
* Expected space complexity.

Follow the approved access pattern analysis.

Do not replace an efficient approved approach with an easier but unnecessarily inefficient implementation.

11.5 Edge Cases and Invariants

Identify the important edge cases and business invariants that the implementation must preserve.

Explain how the task will handle them.

11.6 Verification Plan

Identify how the task will be verified.

Include relevant:

* Unit tests.
* Functional tests.
* Integration checks.
* Concurrency tests.
* Complexity checks.

Provide these explanations before implementation, not retrospectively.

For parallel tasks, present their explanations and pseudocode together before dispatching them.

Do not wait for individual approval unless a significant design change is required.

12. Actual Coding Workflow

After presenting the task explanation and pseudocode, implement the functionality.

The implementation must follow:

* Part 1 engineering standards.
* Part 2 approved architecture.
* Approved method contracts.
* Approved data structure decisions.
* Approved business rules.
* Task-specific pseudocode.

Create actual implementation files in the project workspace.

Do not merely display code snippets without creating the required project files when file-writing capabilities are available.

12.1 Implementation Order Within a Task

Implement task-specific components in dependency order.

A task may involve:

* Required domain definitions.
* Persistence functionality.
* Business logic.
* Supporting algorithms.
* Tests.
* Driver integration.

Adapt the internal sequence to the actual dependencies.

Do not generate all application components upfront if they are not yet required.

12.2 Code Quality During Implementation

Ensure:

* Meaningful names.
* Clear responsibilities.
* Idiomatic Go.
* Appropriate error handling.
* Encapsulation.
* Correct pointer and value semantics.
* Efficient algorithms.
* Appropriate synchronization.
* Readable control flow.

Add comments for non-obvious logic.

Do not add unnecessary boilerplate.

12.3 Implementation Completeness

Do not leave:

* Placeholder implementations.
* Unimplemented mandatory methods.
* Artificial success responses.
* Silent error handling.
* Hardcoded results.
* Incomplete business workflows.
* Temporary shortcuts that violate required complexity.

If a task cannot be completed, explicitly report its status and blocker.

13. Incremental Integration

Integrate completed tasks as soon as their dependencies are available.

Do not wait until every development agent finishes before attempting integration.

For each completed task:

1. Review changed files.
2. Verify shared contract compliance.
3. Review important business logic.
4. Verify required complexity.
5. Integrate the changes.
6. Run relevant tests.
7. Run an integrated compilation check.
8. Update the requirement coverage matrix.
9. Update the implementation progress tracker.

If integration fails, resolve the issue before allowing dependent tasks to proceed.

Maintain a compilable application at meaningful integration checkpoints.

Do not accumulate unresolved integration problems until the end.

14. Continuous Testing

Testing must occur throughout development, not exclusively after implementation.

Each development task must include relevant verification.

Where independent test development is possible, use testing agents in parallel with development agents.

Testing agents may:

* Derive tests from original requirements.
* Develop boundary and negative test cases.
* Develop integration tests based on approved contracts.
* Identify missing scenarios.
* Review completed functionality.

Testing agents must coordinate file ownership with development agents.

Do not allow tests to redefine expected behavior independently of the original requirements.

14.1 Per-Task Verification

After implementing a task:

* Format changed Go files.
* Compile affected packages.
* Run relevant tests.
* Verify expected behavior.
* Verify important business invariants.
* Verify actual algorithmic complexity.
* Run concurrency checks when relevant.

Use targeted checks while other agents are actively modifying unrelated components.

Run application-wide checks at stable integration checkpoints.

Relevant commands include:

go fmt ./...
go build ./...
go test ./...

For concurrency-sensitive functionality:

go test -race ./...

Do not claim a task has passed verification unless the checks were actually executed successfully.

15. Parallel Review During Development

Where supported, use independent reviewers while implementation continues.

Potential review responsibilities include:

* Functional correctness.
* Requirement completeness.
* Algorithmic efficiency.
* Concurrency safety.
* Architectural compliance.
* Go code quality.
* Test coverage.

Reviewers should inspect completed or stable components.

Do not allow reviewers to independently modify files owned by active development agents.

Review findings should be communicated to the primary agent.

The primary agent decides:

* Whether a finding is valid.
* Its severity.
* Whether it requires immediate correction.
* Which task or agent should address it.

Avoid repeatedly reviewing unstable code that is still being actively implemented.

16. Progress Tracking

Maintain a concise implementation progress tracker throughout development.

Use a format such as:

Task	Dependencies	Assigned Agent	Implementation Status	Verification Status	Blockers

Supported statuses include:

* Pending.
* Ready.
* In Progress.
* Implemented.
* Integrated.
* Verified.
* Blocked.
* Deferred.

A task is not complete merely because code has been written.

Mark it verified only after relevant integration and testing have succeeded.

At meaningful checkpoints, report:

* Completed tasks.
* Currently executing tasks.
* Parallel tasks.
* Remaining tasks.
* Mandatory requirement coverage.
* Current build status.
* Current test status.
* Known blockers.
* Remaining time, when available.

Do not provide excessive progress messages that interrupt development.

17. Handling Design Deviations

If implementation reveals a significant issue with the approved design:

1. Explain the issue.
2. Explain why the existing design is insufficient.
3. Propose the required modification.
4. Explain its impact on affected components.
5. Explain its complexity impact.
6. Explain its concurrency and consistency impact.
7. Update relevant contracts.
8. Update the implementation roadmap.
9. Recheck requirement coverage.

Do not silently introduce major architectural changes.

Minor implementation decisions that do not alter approved contracts, behavior or complexity may be made autonomously.

Document significant decisions.

18. Scope and Time Control

Continuously monitor progress against the target completion time.

Prioritize:

1. Mandatory functional requirements.
2. Business invariants.
3. Efficient core algorithms.
4. Working integrated functionality.
5. Important edge cases.
6. Concurrency correctness.
7. Meaningful automated tests.
8. Optional requirements.
9. Bonus requirements.
10. Cosmetic improvements.

Do not implement optional functionality while mandatory functionality remains incomplete unless independent agents can safely work on it without delaying mandatory completion.

If time becomes limited:

* Reduce unnecessary implementation complexity.
* Avoid risky architectural changes.
* Preserve working functionality.
* Defer low-priority enhancements.
* Preserve sufficient time for final verification.

Do not sacrifice correctness merely to mark more tasks complete.

19. Implementation Completion Criteria

Part 3 is complete when:

* All mandatory implementation tasks are completed.
* Required components are integrated.
* The application compiles.
* The driver executes required workflows.
* Relevant task-level tests pass.
* Shared contracts remain consistent.
* Required complexity is preserved.
* Important business invariants are enforced.
* No unresolved critical integration issues remain.

Provide a concise implementation summary containing:

* Completed functionality.
* Files created or modified.
* Requirement coverage.
* Current build status.
* Current test status.
* Significant implementation decisions.
* Known limitations.
* Remaining issues.

Proceed to Part 4 for independent comprehensive testing, performance verification and engineering review.
