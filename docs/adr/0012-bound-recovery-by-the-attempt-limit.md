# ADR 0012: Bound recovery by the attempt limit

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 2026-12-11 |
| Deciders | Justus Perillieux |
| Supersedes | — |
| Related | PRD-0001 (FR-JOBS-08, FR-JOBS-10), ADR-0005, ADR-0011 |

## Context

Claims already count toward `RetryPolicy.MaxAttempts`. The recovery path
currently requeues jobs whose worker stops heartbeating at any attempt count.
A job that consistently crashes its worker can therefore restart forever.

## Decision drivers

- Apply the same attempt limit to handler failures and worker loss.
- Preserve the fencing checks and immediate recovery of jobs with budget left.
- Record a terminal outcome that the existing dependency rules can propagate.

## Considered options

- Enforce the budget in the shared recovery transition. The expiring job and
  any failed dependents are written under the existing atomic store operation.
- Check the budget on each claim. This needs a new terminal transition for an
  already pending job and changes claim ordering and the backend SQL.

## Decision

After the existing attempt ID, fence and observed deadline checks, cancellation
takes precedence. With attempts left, the job becomes pending at the recovery
time. At or above `MaxAttempts`, record a sanitized `attempt_expired` failure and
use the existing terminal transition to propagate dependency failures.

## Consequences

Every bundled store enforces the limit using its shared recovery transition.
Custom stores must apply the same rule to pass the conformance suite. Jobs
already requeued by an older release can consume an additional claim under the
existing pending-job claim rules. An expired attempt recovered after upgrading
uses the recorded count, including any claims made before the upgrade.

## Links

- [Fenced recovery](0011-recovery-and-schedules-as-idempotent-reconciliation.md)
