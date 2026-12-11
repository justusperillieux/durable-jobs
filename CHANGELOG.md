# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
While the major version is `0`, a minor release may break the API.

## [Unreleased]

## [0.3.1] - 2026-12-11

### Changed

- Update sibling module dependencies:
  - `concurrency` v0.4.0.
  - `distributed-coordination` v0.2.1.
  - `messaging` v0.2.1.
  - `reconciliation` v0.3.1.

## [0.3.0] - 2026-12-11

### Added

- `ErrNonRetryable` lets handlers mark a failure as terminal.

### Changed

- Update the reconciliation dependency to v0.3.0.

## [0.2.1] - 2026-12-11

### Fixed

- Recovery fails jobs whose expired attempt exhausted `MaxAttempts` and
  applies the normal dependency failure rules.

## [0.2.0] - 2026-12-11

### Changed

- The module path is now `github.com/justusperillieux/durable-jobs`. Update imports
  from `github.com/justusschock/durable-jobs`.
- Requires `github.com/justusperillieux/concurrency` v0.2.0, `github.com/justusperillieux/distributed-coordination` v0.2.0, `github.com/justusperillieux/messaging` v0.2.0 and `github.com/justusperillieux/reconciliation` v0.2.0, their first releases at the new path.
- `backend/postgres` moves to `github.com/justusperillieux/durable-jobs/backend/postgres`
  and is released as `backend/postgres/v0.2.0`, requiring this release.

## [0.1.0] - 2026-10-18

First public release.

### Added

- `DurableClient` (`NewClient`): validated `Enqueue` that persists a job
  before publishing its queue wakeup, plus `Get` and `Cancel`.
- `Worker` (`NewWorker`): claims jobs under a coordination lease whose
  fencing token guards every heartbeat, completion and failure; `Run` polls
  and `RunOne` executes at most one job.
- Retries with bounded exponential backoff (`RetryPolicy`, `RetryDelay`);
  handler panics and missing handlers are recorded as non-retryable
  failures.
- Cooperative cancellation of pending and running jobs.
- `NewRecoveryEngine`: returns expired attempts to their queue through a
  fenced compare-and-swap, built on `reconciliation`.
- `Scheduler` (`NewScheduler`): one-shot and fixed-interval schedules with
  idempotent occurrence IDs and revision-fenced cursors.
- Dependency workflows through `DependsOn`: failed or canceled
  prerequisites fail their dependents transitively.
- `Catalog`: bounded, queue-scoped, cursor-paginated job listing
  (`ListJobPage`), and typed lifecycle `Event`s published through
  `messaging`.
- Stores with identical semantics: `backend/memory` and `backend/bolt`
  (crash-safe bbolt, with a read-only mode).
- `backend/postgres`: a PostgreSQL store for multi-replica deployments with
  embedded migrations (`Migrate`), released as a separate module under the
  tag `backend/postgres/v0.1.0`.
- Package `storetest`: the `Run`, `RunCatalog` and `RunSchedule` contract
  suites for store implementations.
- Requirements and architecture decision records under `docs/`.

Requires Go 1.25 or newer.

[Unreleased]: https://github.com/justusperillieux/durable-jobs/compare/v0.3.1...HEAD
[0.3.1]: https://github.com/justusperillieux/durable-jobs/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/justusperillieux/durable-jobs/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/justusperillieux/durable-jobs/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/justusperillieux/durable-jobs/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/justusperillieux/durable-jobs/releases/tag/v0.1.0
