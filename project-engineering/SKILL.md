---
name: project-engineering
description: >-
  Scaffold new software projects and improve existing ones across languages and
  stacks. Use for engineering requirements, technical plans, feature
  implementation, bug fixes, behavior-preserving refactors, code review,
  verification, and defensive dependency or infrastructure audits. Adapt to
  the repository, requested outcome, and risk of the change.
---

# Project Engineering

Take the request from intent to verified outcome. Start at the stage the user needs and stop at the requested deliverable.

## Select the workflow

| Request | Workflow |
| --- | --- |
| Scope, specification, or ticket | Use [requirements.md](references/requirements.md). Inspect the code and deliver the requested requirements or handoff. |
| New project or starter | Use [scaffolding.md](references/scaffolding.md) and [delivery.md](references/delivery.md). Deliver a runnable baseline around the first useful behavior. |
| Feature, enhancement, or bug fix | Use [delivery.md](references/delivery.md). Add the requirements guide for material uncertainty or high-risk changes. |
| Behavior-preserving refactor | Use the refactor section of [delivery.md](references/delivery.md). Establish the behavior baseline before moving code. |
| Review a diff, change, or PR | Use [review.md](references/review.md). Inspect, verify safely, and report findings. |
| Audit dependencies, images, or infrastructure | Use [defensive-audit.md](references/defensive-audit.md). Verify exposure and plan remediation within the authorized scope. |

Combine workflows when requested. A review-only request stays read-only with respect to project changes. A requirements-only request ends with the specified record or handoff.

## Establish context and scale the work

1. Identify the user or caller, desired outcome, deliverable, and behavior that should be preserved. Read applicable repository instructions first. Inspect the relevant entry point, callers, nearest established pattern, manifests, lockfiles, tests, and CI as needed. Check the Git working state and preserve in-progress user changes. For a greenfield project, discover its intended consumers and execution environment.
2. Distinguish requested behavior, observed behavior, assumptions, and unresolved decisions. Keep a small clear change lightweight. For a contained feature, record observable acceptance and the boundary of the change. For consequential changes, use the deeper requirements checklist where applicable, especially for persisted data, identity, critical calculations, public contracts, third-party services, or workflows that can overlap a rollout.
3. Ask focused questions only where an unresolved decision materially affects correctness, security, data, compatibility, or the requested outcome. Continue independent work while waiting. Proceed on routine reversible decisions and disclose material assumptions. Keep a handoff draft when a blocking decision is open, even when asked to avoid questions.
4. Reuse established commands, abstractions, and conventions when they fit. For new choices, prefer the simplest supported option that satisfies explicit constraints. Discover project tooling, architecture, and delivery procedures from evidence.

## Verify and finish

- Tie verification to observable outcomes and the actual entry point. Start with a focused check, expand to relevant repository checks, and inspect the final changes for unrelated edits and regressions.
- Report what was delivered, how it was verified, material assumptions, and the limits of the evidence. Distinguish a check failure from an unavailable check and from a pre-existing failure you reproduced.
- Follow explicit authorization for external writes, publication, deployments, destructive operations, and live infrastructure changes. Keep local engineering work moving wherever it is independent of those actions.
