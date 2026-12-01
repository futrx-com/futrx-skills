# Evidence-driven review

1. Resolve the exact PR, diff, commit range, or files. Use the target merge base for branch reviews and the parent for a single commit where applicable. For a working-tree review, inspect staged and unstaged changes and relevant untracked source. Preserve the index and worktree. With only an artifact, state comparison limits.
2. Trace changes through real callers, relevant project requirements, tests, and configuration. Inspect applicable risks in impact order.

| Risk | Follow the evidence |
| --- | --- |
| Data safety and rollout | Look for broad writes, destructive or irreversible operations, missing migration artifacts, generated SQL surprises, mixed versions, locks, resumable backfills, and recovery gaps. |
| Access and privacy | Trace every relevant entry point to effective identity, permission, and ownership checks. Check tenancy, validation at trust boundaries, sensitive data in logs or responses, and secret handling. |
| Correctness and resilience | Check boundaries, invariants, ordering, precision, concurrency, retries, cancellation, partial failure, cleanup, and resource growth. |
| Existing consumers | Trace compatibility for public fields and commands, existing records, sessions, cached values, retained clients, queued work, and pending links or events as applicable. |
| User-facing behavior | Check recovery, accessibility, and supported locales. Trace catalog keys, plural rules, interpolation, fallback, and text direction where used. |
| Dependencies and verification | Verify manifest and lockfile consistency, supported versions, dependency impact, and evidence for changed behavior. Check supplied advisory evidence when relevant. |

3. Use relevant existing checks where feasible. Inspect commands for side effects before running them. Use available tooling and evidence without installing dependencies or executing untrusted lifecycle scripts merely to review.
4. Report actionable defects introduced or exposed by the change. Cite the changed line or reachable entry point, explain the trigger and user impact, and propose the smallest correction. Label pre-existing findings and distinguish open questions and coverage gaps from confirmed defects. Group symptoms sharing the same root cause.

Follow the project's review format when available. Otherwise, order findings by severity and report inspected scope, verification, and verdict:

- **Blocker** — Demonstrated correctness, security, data loss, or production failure requiring correction.
- **Should-fix** — Evidence of material compatibility, verification, operational, or maintainability risk that needs resolution.
- **Nit** — A concrete optional improvement.

Use `changes-required` if a blocker or should-fix remains. Use `incomplete` if a material evidence gap prevents a verdict and no confirmed finding already requires changes. Otherwise use `approved` for the reviewed scope. When a required structured output contract is unavailable, state the limitation and deliver the findings in a readable form.
