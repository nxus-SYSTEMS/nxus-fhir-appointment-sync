# Research — Offline FHIR R4 Appointment Sync

**Status** · Phase 0 design decisions, 2026-12-10. This review used the [native specification](spec.md) and local imported intake. Independent local reviews covered sync correctness and delivery constraints. No external service was accessed.

## Local runtime and verification

**Decision** · Use Python 3.11 for development and CI, `uv` with a checked-in lock, standard-library runtime modules, and pytest for feature tests. Keep the core callable independently of the CLI. Provision the interpreter and locked development artifacts separately, then run validation with downloads disabled. Support a source-tree demo using the installed interpreter and `PYTHONPATH=src`.

**Rationale** · The runtime can replay fixtures using the existing interpreter. The lock makes the test environment repeatable without giving the demo a package-server or application-account dependency. The scaffold's optional Spec-Kit dependency belongs to the build tooling.

**Alternatives considered** · A service or FHIR SDK adds an integration the offline exercise does not need. Depending on first-time package resolution during replay would fail the no-network scenario.

## Bounded fixture traversal

**Decision** · Traverse fixture-local page tokens through a thin adapter. Count the initial page toward a 20-page cap. Reject duplicate next tokens, unresolved tokens, malformed pages and invalid matches. A terminal twentieth page can succeed. A continuation from that page fails before page 21 is retrieved.

**Rationale** · Alpha acceptance requires a finite documented cap. Twenty pages is a planning choice that comfortably covers the fixture and makes the limit testable. The page adapter controls the interrupted-fetch case without making HTTP part of Alpha.

**Alternatives considered** · Unbounded traversal cannot terminate reliably on bad links. Applying pages as they arrive can expose changes from a poll that later fails.

## Ordering and local state

**Decision** · Treat timestamps as the only freshness signal within an appointment identity, and compare usable timestamps after exact UTC normalization. Validate the entire set of observations for an identity before selecting the freshest projection. Reject any unresolved disagreement between differing projections with equal or unusable times. Scope the checkpoint by source, patient and time window.

**Rationale** · Validation across pages exposes conflicts independent of traversal order. Selection preserves the freshest comparable value even when a repeated projection carries only a metadata change. A scoped checkpoint describes exactly which query completed.

**Alternatives considered** · Sorting opaque versions, using page order to resolve changes, or treating absence as cancellation would violate the acceptance scenarios. A global checkpoint would conflate independent source or query scopes.

## Atomic commit and independent evidence

**Decision** · Use a file-backed SQLite store and one transaction for reconciliation, row writes and checkpoint advance. Read committed rows and checkpoint in one transaction on a separate connection. Bind each store to Alpha's one configured patient/window and keep source namespaces separate. A complete empty or no-op poll advances its scope's success sequence while preserving schedule rows. Confirmed rollback preserves both prior values. A potentially committed poll requires readback before any retry.

**Rationale** · A real transaction and independent readback can demonstrate rollback and recovery. The success sequence is a local marker and carries no upstream ordering meaning.

**Alternatives considered** · An in-memory singleton or a trace emitted by the writer alone could not independently prove durable committed state. A per-page checkpoint conflicts with restart-from-first-page recovery.

## Deferred integration

The Epic developer sandbox and SMART launch remain outside this plan. E07 is a future local test-double scenario and E08 requires separate authorization and verified non-production access. Account registration or sign-in does not establish that an approved client or usable sandbox appointment exists. Offline validation makes no connectivity or production qualification claim.
