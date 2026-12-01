# Requirements and handoff

## Choose the level of detail

- For an isolated, clear change, capture the outcome and its verification in the implementation workflow.
- For a bounded feature or multi-file fix, define the caller, changed behavior, compatibility, and observable acceptance criteria. Record the modules and contracts the engineer should inspect.
- For consequential changes, map trust boundaries, existing records and users, domain invariants, failure modes, compatibility, rollout, and recovery. Scope depth follows uncertainty and impact. A change spanning a UI and API can still be routine if it follows an established contract.

Use the request and approved specs for intent. Use source, tests, and documentation for current behavior and constraints. Resolve decisions from existing evidence before asking. Keep questions small and describe the behavior or tradeoff each answer controls.

## Establish acceptance

- Identify entry points, actors, roles, and ownership. Define expected inputs, validation, outputs, side effects, and error behavior.
- Cover normal flows, relevant boundaries, failures, and behavior existing callers depend on. Write observable criteria with stable IDs when multiple coding or verification tasks refer to them. Use Given/When/Then where it improves precision.
- For critical calculations and automated decisions, identify the source of truth, examples, rounding and precision, ordering, thresholds, defaults, and how older results should be treated when rules change.
- For data and migrations, identify the system of record, existing records and writers, retention, backfill behavior, rollout order, and rollback or recovery expectations.
- For identity and privacy, specify allowed actors and operations, object or tenant boundaries, public entry points, session effects, and audit or retention needs.
- For integrations and ongoing work, specify ownership, timeouts, retries, duplicates, out-of-order events, resumption, and the fate of in-flight work during release. For AI integrations, define observable quality criteria and the behavior when the provider is unavailable or returns invalid output.
- For user-facing changes, capture required loading, empty, error, and recovery states. Apply project accessibility and localization conventions. Record performance or reliability targets only when supplied or justified by evidence.

## Produce the requested handoff

| Section | Content |
| --- | --- |
| Goal and caller | Problem, intended outcome, affected consumer |
| Scope and preserved behavior | Included behavior, exclusions, contracts, existing-user impact |
| Acceptance criteria | Observable success, failure, and edge cases |
| Constraints and risks | Relevant project conventions, data, access, operations, and evidence |
| Coding tasks | Small ordered steps linked to acceptance criteria, with prerequisites and affected areas where known |
| Verification and rollout | Required evidence, release sequencing, recovery, and next owner where applicable |
| Decisions and readiness | Confirmed decisions, assumptions, deferred items, and open blockers |

Keep design decisions at the level the user or architecture requires. Describe test coverage needs in a ticket and leave test implementation to the authorized delivery workflow. Mark an unresolved material decision explicitly and keep the ticket in draft. Apply confirmation and persistence conventions when required by the task. Use the actual workflow or name the next role and deliverable if tooling is unavailable. Track spec revisions against affected tasks and update progress from verification evidence.
