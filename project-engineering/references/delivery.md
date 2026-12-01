# Implementation, refactoring, and verification

## Implement a behavior change

- Trace the affected behavior from its public entry point through validation, authorization, domain rules, storage or I/O, and error handling where applicable. For bugs, reproduce expected versus actual behavior through a safe existing check when possible. For security findings, use defensive inspection and ordinary verification of the corrected behavior.
- Change the smallest coherent unit that satisfies acceptance. Reuse the project abstractions that own the relevant policy. Keep derived values, state transitions, configuration, and validation with their appropriate owners. Define public contracts deliberately and map external data at trust or deployment boundaries.
- Validate runtime configuration at the boundary that loads it. Keep configuration defaults with one owner. Where components deploy independently, connect them through explicit contracts and translate transport, storage, and provider representations at their owning boundaries.
- Preserve unaffected API, event, file, session, and CLI contracts. Check older records and overlapping worker or client versions when relevant. For user surfaces, reuse accessibility, localization, and interaction conventions.
- For compatibility-sensitive data changes, sequence additive schema or format changes, transition readers and writers, backfill where needed, verify coverage, and remove the old shape in a later compatible step. Make backfills bounded, resumable, and idempotent where needed. Account for locks, concurrent writes, partial failure, retries, and recovery. Inspect generated migration output before any authorized execution.
- For long-running workflows, pin down ownership and cancellation. Keep retries and concurrency safe through explicit state transitions, bounded timeouts, and duplicate handling where relevant. Put resource startup and cleanup under a clear lifecycle.

## Refactor with behavior held constant

1. Identify the structural issue with a source location and a concrete maintenance or correctness cost. Trace observable behavior including output, errors, ordering, timing commitments, side effects, lifecycle, and public imports. Include current quirks in the baseline.
2. Identify one owner for each invariant. Separate presentation, policy, transport, persistence, and infrastructure only where they change independently. Keep concrete I/O out of policy when that boundary improves clarity or testing. Preserve the project's idioms and dependency direction. Use precise names and types that make invalid states hard to represent.
3. Apply SOLID where it addresses a concrete problem. Keep one coherent reason for a unit to change, introduce variants when there is a real family of behaviors, ensure substitutions honor the full contract, keep consumer interfaces small, and wire implementation details at the composition point when a seam is justified.
4. Make small reversible moves. Extract behind a temporary delegation, run the narrow check, move callers, and remove temporary adapters when safe. Use language-aware moves and renames where available. Introduce a narrow interface only where a real policy boundary, variation, or testing need earns it.
5. Use existing checks and add focused characterization only where behavior could silently drift and existing coverage misses it. Report unrelated defects separately. If a behavior change is required, make it explicit and proceed only within the authorized behavior-change scope.

## Verify the delivered work

- Map acceptance criteria to checks through supported entry points. Run the narrowest meaningful check first, then relevant build, format, lint, typing, tests, or smoke checks using repository commands. Add focused coverage when required or when existing checks would miss a specific regression.
- Inspect ordinary and boundary cases that follow from the change, including invalid or missing input, old data, retries, permissions, and partial failures where relevant. Use isolated or safe data for checks that write.
- Compare before and after when diagnosing failures. Review the final diff, including affected generated artifacts, lockfiles, and migrations. Remove temporary code and debug output and preserve unrelated edits.
- Where delivery includes rollout, identify start and stop conditions, health signals, what can be rolled back, and how persistent state can be recovered. Report checks actually run and material gaps.
