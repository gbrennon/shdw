# `shdw-domain` Responsibility Draft

This document defines the first domain model that will be implemented in the `shdw-domain` crate.

## Boundary

`shdw-domain` is the innermost layer. It contains business concepts and
behavior only. It must not depend on the CLI, databases, filesystems, GitHub,
agent runtimes, operating-system APIs, or serialization frameworks.

The crate groups concepts by role instead of repeating the crate name in a
nested `domain/` directory:

- `aggregate_roots/` contains aggregate roots.
- `entities/` contains entities owned by aggregates.
- `value_objects/` contains validated domain values.
- `errors/` contains domain error values.

Each source file owns one struct or one closely related value-object type.
Each role-level `mod.rs` only declares and re-exports its files; behavior
belongs on the type that owns it. A policy module will be added only when a
standalone domain policy emerges.

## Aggregate Design

`PullRequest` is the aggregate root and the largest aggregate. It owns the
review lifecycle and contains reviews, which in turn contain review findings.
External layers should interact with reviews and findings through the
`PullRequest` behavior rather than mutating collections directly.

```text
PullRequest (aggregate root)
└── Review (entity)
    └── ReviewFinding (entity)

ReviewVerdict, FindingSeverity, and FindingStatus are value objects.
```

The first model will use these value objects to prevent raw strings and
unvalidated primitives from leaking into entities:

- `PullRequestId`, `ReviewId`, and `FindingId` identify domain objects.
- `ReviewerId` identifies the reviewer submitting a review.
- `BranchName` represents a validated branch name.
- `CommitSha` represents a validated commit identifier.
- `NonEmptyText` represents required human-readable text.
- `ReviewVerdict` represents review outcome.
- `FindingSeverity` and `FindingStatus` represent finding classification and
  lifecycle.

## Initial Behaviors

The initial implementation will keep behavior small but meaningful:

- `PullRequest::submit_review` adds a review while rejecting duplicate review
  identifiers.
- `PullRequest::review` retrieves a review by identifier.
- `PullRequest::reviews` exposes an immutable view of submitted reviews.
- `Review::add_finding` adds a finding while rejecting duplicate identifiers.
- `Review::resolve_finding` marks a finding resolved by identifier.
- `Review::submit_verdict` records the review verdict.
- Value objects validate required text, branch names, commit identifiers, and
  identifiers at construction time.

State-changing behaviors consume the current value and return a new value;
there are no mutable receivers or setter methods. Constructors and behaviors
return domain errors instead of panicking on invalid input. No persistence,
transport, or external side effects belong in this crate.

## Testing Rules

Every domain source file will contain focused unit tests for its public
behavior and validation failures. The domain crate must pass its full test
suite, and coverage tooling should report 100% line coverage for the crate's
source files. Tests will not use mocks because the domain layer has no external
collaborators.

## Deferred Work

Persistence mappings, API payloads, GitHub review synchronization, agent hook
integration, CLI formatting, and infrastructure-specific error types are
outside this bootstrap. They will be added by outer crates through explicit
ports and adapters.
