# ADR 0013: Classify non-retryable handler errors

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-11 |
| Deciders | Justus Perillieux |
| Supersedes | — |
| Related | FR-JOBS-06, ADR-0004 |

## Context

Workers retry every handler error within the job's attempt budget. A handler
can sometimes establish that the same request will fail on every retry, for
example when a referenced resource has been permanently removed.

## Considered options

- Add a retry classifier callback to every worker. This can classify external
  errors centrally, but introduces configuration and error handling at another
  boundary.
- Let handlers mark an error by wrapping a sentinel. Classification stays
  with the code that knows whether repeating the operation can succeed.

## Decision

A handler can return or wrap `ErrNonRetryable`. The worker matches it with
`errors.Is` and records an ordinary sanitized `handler_error` with
`Retryable` false. Other handler errors keep their retry behavior. The store
still checks the current fence and gives cancellation precedence.

## Consequences

Applications can terminate permanent failures immediately while continuing to
diagnose their underlying errors locally. Existing handlers and persisted
records use the same result and failure structures.
