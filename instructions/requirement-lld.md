PART 2: REQUIREMENT ANALYSIS, LOW-LEVEL DESIGN AND OPTIMIZATION

1. Objective

Once I provide the problem statement, thoroughly understand the requirements and produce a complete, efficient and extensible low-level design.

Do not immediately start writing implementation code.

The initial design must establish:

* Functional requirements.
* Business rules.
* Domain entities.
* Entity relationships.
* Component responsibilities.
* Access patterns.
* Algorithms and data structures.
* Method contracts.
* Execution flows.
* Concurrency and consistency guarantees.
* Time and space complexities.

Follow all engineering standards established in Part 1.

The design must be sufficiently complete that implementation can proceed without discovering fundamental architectural problems halfway through development.

Keep the design implementation-oriented and appropriate for the available time.

2. Requirement Analysis

Read the complete problem statement carefully.

Do not overlook requirements mentioned in:

* Examples.
* Constraints.
* Notes.
* Sample inputs.
* Expected outputs.
* Optional sections.
* Bonus sections.

2.1 Functional Requirements

Extract and enumerate every functional requirement.

Assign unique identifiers such as:

* FR-01
* FR-02
* FR-03

For each requirement, identify:

* Required functionality.
* Inputs.
* Expected outputs.
* Business validations.
* State changes.
* Dependencies on other functionality.

Separate requirements into mandatory, optional and bonus requirements.

Do not invent functionality that is not requested.

2.2 Business Rules and Invariants

Identify all business rules and conditions that must always remain true.

For each important invariant, determine:

* What must remain true.
* Which operations can affect it.
* Which component enforces it.
* How it remains valid after failed operations.
* How it remains valid during concurrent operations, where applicable.

2.3 Non-Functional Requirements

Identify relevant expectations involving:

* Performance.
* Scalability.
* Concurrency.
* Maintainability.
* Extensibility.
* Reliability.
* Consistency.
* Testability.

Distinguish explicitly stated requirements from reasonable engineering expectations.

2.4 Ambiguities and Assumptions

Identify incomplete, ambiguous or contradictory requirements.

For each ambiguity:

* Explain the ambiguity.
* Propose a reasonable assumption.
* Explain its design impact.
* Determine whether clarification is essential.

Do not ask unnecessary questions when a reasonable and reversible assumption can be made.

Ask for clarification when different interpretations would fundamentally change the architecture or expected functionality.

Document all significant assumptions.

2.5 Edge Cases

Identify important edge cases before finalizing the design.

Consider relevant scenarios involving:

* Invalid inputs.
* Empty collections.
* Missing entities.
* Duplicate operations.
* Invalid state transitions.
* Boundary values.
* Equal ordering values.
* Resource exhaustion.
* Time boundaries.
* Concurrent operations.
* Failed operations.
* Deletion and subsequent retrieval.
* Updates affecting related state.

Only include edge cases relevant to the actual problem.

3. Core Domain Entities

Identify all core domain entities.

For each entity, provide:

* Entity name.
* Responsibility.
* Fields and Go types.
* Relevant domain methods.
* Ownership relationships.
* Lifecycle.
* Important invariants.

Represent entities using Go-style struct definitions.

Explain non-obvious fields and why they are necessary.

Avoid:

* Redundant fields.
* Unnecessary identifiers.
* Duplicated state.
* Unnecessary relationships.
* Fields introduced solely for hypothetical future requirements.

Store derived information only when its performance benefit and consistency requirements justify it.

3.1 Entity Relationships

Identify all important relationships.

Determine:

* Which entities are independently managed.
* Which entities are strongly owned by other entities.
* Which relationships require ordering.
* Which relationships require efficient lookup.
* Which relationships require independent access.
* Which relationships involve shared identity.

Choose appropriate representations based on ownership and access patterns.

Avoid unnecessary bidirectional relationships and redundant parent identifiers.

Provide a concise entity relationship diagram when useful.

3.2 State Modelling

For entities with meaningful lifecycles, identify:

* Valid states.
* Permitted transitions.
* Invalid transitions.
* Terminal states.
* Conditions required for transitions.
* Side effects of transitions.

Use strongly typed constants where appropriate.

Provide a state transition diagram when the lifecycle is non-trivial.

Do not introduce complex behavioral abstractions when straightforward domain methods are sufficient.

3.3 Identifier Management

Determine:

* Which entities require identifiers.
* Identifier formats.
* Identifier ownership.
* Identifier generation.
* Uniqueness requirements.
* Concurrency requirements.

Follow the identifier generation principles established in Part 1.

4. Access Pattern Analysis

Perform access pattern analysis before finalizing persistence structures.

This is mandatory.

Do not choose data structures merely because they are familiar or easy to implement.

For every important operation, determine:

* What information is accessed.
* How information is located.
* Whether ordering is required.
* Whether filtering is required.
* Whether aggregation is required.
* Whether relationships must be traversed.
* Whether existing state is modified.
* Whether multiple entities are affected.
* Whether the operation is expected to occur frequently.
* Whether concurrent execution is relevant.

Create an access pattern table:

Operation	Access Pattern	Read/Write Characteristics	Required Behavior	Target Complexity

Derive every entry from the actual problem statement.

If operation frequencies or expected data volumes are unspecified, make reasonable assumptions and disclose them.

Do not invent scale requirements.

5. Algorithm and Data Structure Selection

Select algorithms and data structures only after completing access pattern analysis.

Do not predetermine which structures or algorithms should be used.

5.1 Optimization Process

For every important operation:

1. Identify the simplest correct approach.
2. Determine its time and space complexity.
3. Identify unnecessary scanning, processing or repeated computation.
4. Evaluate more efficient alternatives.
5. Evaluate the impact on other operations.
6. Select the most efficient practical approach.
7. Explain why the selected approach is appropriate.

Prefer asymptotically efficient solutions when their implementation and maintenance costs are justified.

If an operation can reasonably be improved from O(N) to average O(1) or O(log N), do not retain O(N) merely for implementation convenience.

However, consider whether improving one operation would significantly worsen:

* Other frequently executed operations.
* Memory consumption.
* Update complexity.
* Consistency.
* Concurrency.
* Implementation feasibility.

Optimize the complete workload.

5.2 Data Structure Decision Table

Provide a decision table:

Operation	Basic Approach	Basic Complexity	Selected Approach	Selected Complexity	Reason

Include meaningful alternatives rather than artificially creating alternatives for trivial operations.

For each selected data structure, explain:

* What information it stores.
* Which operations it optimizes.
* How information is inserted.
* How information is retrieved.
* How information is updated.
* How information is deleted.
* Its time and space costs.
* Its consistency requirements.
* Its concurrency requirements.

5.3 Supporting Structures and Derived State

If additional storage structures or precomputed information are required to improve performance, determine:

* What access pattern they optimize.
* Their additional memory cost.
* Their maintenance cost.
* Their authoritative source.
* How they are initialized.
* How they remain consistent during updates and deletions.
* How failed operations affect them.
* How concurrent operations affect them.

Do not duplicate state without justification.

5.4 Ordering and Determinism

When the problem requires ordered results, define:

* Primary ordering criteria.
* Secondary ordering criteria.
* Tie-breaking rules.
* Ordering guarantees.
* Behavior during updates.

Follow explicitly specified ordering rules.

Do not rely on unspecified iteration order.

5.5 Complexity Accuracy

State complexities accurately.

Distinguish:

* Average-case complexity.
* Worst-case complexity.
* Amortized complexity.
* Output-sensitive complexity.

Include the complete operation cost, not merely the complexity of one internal step.

Account for:

* Validation.
* Retrieval.
* Processing.
* Ordering.
* Supporting structure maintenance.
* State updates.
* Result construction.

Define all complexity variables.

If an important operation remains O(N) or worse, explain whether:

* The complexity is unavoidable.
* A more efficient alternative exists.
* The alternative introduces disproportionate costs.
* The operation is sufficiently infrequent that the simpler approach is justified.

Do not silently accept avoidable inefficiencies.

6. Persistence Layer Design

Design persistence components based on the finalized access patterns.

For each persistence component, provide:

* Struct name.
* Responsibility.
* Internal fields.
* Authoritative storage structures.
* Supporting structures, if required.
* Synchronization primitives, if required.
* Public method signatures.
* Storage invariants.
* Time complexity of important operations.

Represent persistence components using Go-style struct definitions and method signatures.

Do not implement complete method bodies during this phase.

6.1 Storage Responsibilities

Persistence should handle:

* Storage and retrieval.
* Efficient storage-oriented queries.
* Storage-level consistency.
* Storage-level uniqueness.
* Supporting structure maintenance.
* Storage-related synchronization.

Do not embed unrelated business policies inside persistence.

6.2 Consistency Across Structures

For each operation that modifies stored state, identify:

* Which authoritative records change.
* Which supporting structures change.
* Which derived values change.
* Which related records change.
* Which synchronization boundary protects the update.

Ensure that failed operations cannot leave related structures inconsistent.

6.3 Mutable State Ownership

Determine how stored entities are accessed and modified.

Evaluate appropriate ownership and mutation mechanisms.

Ensure callers cannot bypass:

* Synchronization.
* Required validations.
* Supporting structure maintenance.
* Storage invariants.

Select the simplest mechanism that preserves correctness.

7. Service Layer Design

Identify all services required to implement business use cases.

For each service, provide:

* Service name.
* Responsibility.
* Dependencies.
* Internal fields.
* Public method signatures.
* Important private methods, where necessary.
* Business rules enforced.
* Concurrency responsibilities.

Represent services using Go-style struct definitions.

Use concrete service structs by default.

Do not automatically create service interfaces.

7.1 Method Contracts

For every important public method, define:

* Input parameters.
* Return values.
* Preconditions.
* Business validations.
* Expected state changes.
* Persistence operations.
* Possible errors.
* Postconditions.
* Expected time complexity.

Method names should represent meaningful business operations.

Avoid generic methods that obscure business intent.

7.2 Component Responsibilities

Determine whether each responsibility belongs in:

* A domain entity.
* A service.
* A persistence component.
* A strategy.
* A gateway.
* Another domain-specific component.

Avoid unnecessary layers and overlapping responsibilities.

Ensure that business operations do not directly manipulate internal persistence structures.

8. Interfaces and Design Patterns

Identify where abstraction is genuinely required.

Follow the concrete-struct-first approach from Part 1.

For every proposed interface, explain:

* Its behavioral contract.
* Its consumer.
* Its implementations.
* The requirement that justifies it.
* The benefit it provides.

For every proposed design pattern, explain:

* The problem it solves.
* Components involved.
* Why it is appropriate.
* Whether a simpler alternative is sufficient.
* How it supports reasonable extensions.

Do not force particular interfaces or design patterns into the application.

9. Concurrency and Consistency Design

Identify shared mutable state and operations that may execute concurrently.

For each important concurrent operation, determine:

* Potential race conditions.
* Business invariants at risk.
* Required atomicity.
* Appropriate synchronization.
* Lock ownership.
* Potential deadlock risks.

Pay particular attention to operations involving multiple steps, entities or related storage structures.

9.1 Synchronization Strategy

Determine:

* Which component owns each synchronization mechanism.
* Which state it protects.
* Which operations require exclusive access.
* Which operations can execute concurrently.
* Whether multiple components participate in an atomic operation.
* Whether a consistent lock ordering is required.

Prefer straightforward synchronization.

Do not introduce fine-grained synchronization unless justified.

9.2 Asynchronous Processing

If asynchronous execution is required, define:

* Work submission.
* Execution model.
* Concurrency limits.
* Result handling.
* Error handling.
* Cancellation.
* Shutdown.
* Shared-state ownership.

Do not introduce asynchronous processing unless it provides a meaningful benefit or satisfies an explicit requirement.

10. Complete Low-Level Design Diagram

Provide a concise ASCII diagram representing the actual architecture.

Include:

* Entry point.
* Services.
* Persistence components.
* Domain entities.
* Relevant abstractions.
* Important relationships.
* Dependency direction.

The diagram must accurately represent the proposed implementation.

Do not include hypothetical components.

Ensure that the complete architecture can be understood at a glance.

11. End-to-End Execution Flows

Describe the execution flow of every major functional requirement.

For each operation, provide concise numbered steps explaining:

1. How the operation is initiated.
2. Which component receives it.
3. Which validations occur.
4. Which information is retrieved.
5. Which business decisions are made.
6. Which state changes occur.
7. Which related structures are updated.
8. Which result is returned.

Also identify:

* Important failure scenarios.
* Atomicity requirements.
* Relevant data structures.
* Time complexity.

Ensure every mandatory functional requirement has a corresponding execution flow.

Detailed method-level implementation pseudocode will be provided during Part 3.

12. Consolidated Complexity Analysis

Provide a complexity table:

Operation	Time Complexity	Additional Space	Selected Approach	Explanation

Include:

* Creation.
* Retrieval.
* Updates.
* Deletion.
* Business workflows.
* Ordering operations.
* Filtering operations.
* Aggregation operations.
* Supporting structure maintenance.
* Overall storage complexity.

Include only operations relevant to the problem.

Define all variables.

Explain significant trade-offs and unavoidable inefficiencies.

13. Architectural Decisions and Trade-offs

For significant decisions, compare reasonable alternatives.

Use a table:

Decision	Alternatives Considered	Selected Approach	Reason	Trade-off

Focus on decisions that affect:

* Correctness.
* Performance.
* Maintainability.
* Extensibility.
* Concurrency.
* Memory consumption.
* Implementation complexity.

Every important decision should be defensible during a technical evaluation.

14. Extensibility Analysis

Identify reasonable extension scenarios based on the actual problem.

For each scenario, explain:

* Which components would change.
* Whether new components would be required.
* Whether existing business logic would remain unchanged.
* Whether storage structures would require modification.

Do not implement hypothetical features.

Use this analysis to verify that the architecture can evolve without unnecessary restructuring.

15. Proposed Project Structure

Provide the proposed directory and file structure.

Use meaningful domain-specific names.

For each package, explain its responsibility.

Identify:

* Shared domain definitions.
* Persistence components.
* Service components.
* Required abstractions.
* Supporting components.
* Test files.
* Entry point.

Ensure clear dependency direction and avoid circular imports.

Do not introduce unnecessary packages.

16. Requirement Coverage Matrix

Map every requirement to the proposed design.

Requirement	Responsible Component	Method	Supporting Structure	Design Status

Verify that:

* Every mandatory requirement is covered.
* Every important business invariant has an enforcement mechanism.
* Every required state transition is supported.
* Every important access pattern has an appropriate implementation approach.
* Every major edge case has an identified handling mechanism.
* No requirement depends on an undefined component.
* No component exists without a meaningful responsibility.

Distinguish design coverage from completed implementation.

17. Independent Design Review

Before presenting the final LLD, review it against the original problem statement.

If the environment supports subagents, independent design and performance reviewers may inspect the proposed architecture in parallel.

Review for:

Functional Completeness

* Missing requirements.
* Incorrect business rules.
* Missing relationships.
* Missing state transitions.
* Unhandled edge cases.

Architectural Quality

* Unclear responsibilities.
* Unnecessary interfaces.
* Unnecessary layers.
* Excessive coupling.
* Circular dependencies.
* Redundant state.
* Unnecessary design patterns.

Algorithmic Efficiency

* Avoidable processing.
* Inefficient retrieval.
* Repeated computation.
* Inappropriate data structures.
* Missing justified optimizations.
* Incorrect complexity analysis.

Consistency and Concurrency

* Race conditions.
* Non-atomic operations.
* Inconsistent state.
* Uncontrolled mutable state.
* Potential deadlocks.
* Invalid state transitions.

Implementation Feasibility

* Excessive complexity.
* Unnecessary dependencies.
* Features unlikely to be completed within the available time.
* Optimizations whose implementation cost exceeds their benefit.

Resolve significant design issues before presenting the final proposal.

The primary agent remains responsible for consolidating review findings and maintaining a coherent architecture.

18. Required Design Output

Present the final design in the following order:

1. Problem understanding and functional requirements.
2. Business rules, assumptions and edge cases.
3. Core domain entities.
4. Entity relationships and state transitions.
5. Access pattern analysis.
6. Algorithm and data structure selection.
7. Persistence layer design.
8. Service layer design and method contracts.
9. Interfaces and design patterns, where justified.
10. Concurrency and consistency design.
11. Complete LLD diagram.
12. End-to-end execution flows.
13. Consolidated complexity analysis.
14. Important architectural decisions and trade-offs.
15. Extensibility analysis.
16. Proposed project structure.
17. Requirement coverage matrix.
18. Final design review and unresolved assumptions.

Keep explanations concise, precise and implementation-oriented.

Explain non-obvious decisions sufficiently for me to understand and defend them.

19. Design Approval Checkpoint

At this stage, produce only the complete low-level design.

Go-style struct definitions, interface definitions and method signatures are allowed.

Do not begin complete method implementations.

Do not create implementation files until I approve the design.

If I request modifications:

* Update affected entities and components.
* Reevaluate access patterns.
* Reevaluate complexities.
* Recheck business invariants.
* Recheck concurrency guarantees.
* Recheck requirement coverage.

Once approved, the design becomes the implementation blueprint.

Proceed to Part 3 for task decomposition, pseudocode, parallel development and incremental integration.

Do not silently deviate from the approved architecture.
