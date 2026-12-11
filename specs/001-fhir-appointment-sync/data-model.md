# Data Model — Offline FHIR R4 Appointment Sync

This is the Phase 1 design for [FR-002 through FR-006](spec.md#functional-requirements). All example records are synthetic.

| Entity | Fields and rules |
| --- | --- |
| Search scope | Source namespace, patient reference, inclusive start and exclusive end. Normalize the window to UTC and require start before end. Bind the store to one configured patient and window at initialization. It can serve multiple source namespaces within that binding. A local checkpoint is specific to all four values. |
| Page | Validated FHIR R4 search results, zero or one continuation token, and a retrieval identity used to detect repeats. Tokens belong to the fixture source. |
| Appointment observation | Source namespace, resource type `Appointment`, logical ID, status, start, patient-match evidence, optional opaque source version and optional usable resource-update instant. Only the projected start and status determine visible equality. |
| Mirror row | Composite key of source namespace, resource type and logical ID. Persist normalized start, status, freshest usable resource timestamp when present and its associated opaque source version when present. Store the projection only. |
| Successful-poll checkpoint | Composite scope key and a local success sequence beginning at 1. It advances once per successful complete poll, including valid empty or unchanged results. It is not a resource version, upstream cursor, or server watermark. |
| Readback and poll outcome | A separate reader returns scope-local rows and the checkpoint from one SQLite read transaction. Poll outcomes are committed, rejected, or unknown after possible commit. A committed transaction advances the checkpoint once. |

## Validation and reconciliation

- Require a valid search page and a well-formed scoped Appointment match with a logical ID, status, and a start that denotes an instant. Match the exact configured patient reference against `participant.actor.reference` in the fixture, and apply the scope window to the Appointment start. Use the [fixture contract](contracts/offline-sync.md) for accepted status and search-entry classification. Reject a patient/window mismatch with the initialized store before fetching or reading projections.
- Use only a timezone-qualified, losslessly comparable `meta.lastUpdated` instant for freshness. Normalize comparable instants to UTC. A missing or unsupported timestamp is unusable for ordering. Avoid discarding precision in a way that would turn distinct instants into an apparent tie.
- Compare observations per composite key across the complete poll and against the prior row. If any differing projections have equal or unusable ordering times, reject the poll. Otherwise retain the freshest comparable observation. A single first observation may have no usable time.
- Identical projections with newer usable times update freshness and the associated opaque version without changing visible fields. Equal or unusable timestamps do not replace committed metadata on identical observations. If a first insert has multiple identical candidate observations tied on freshness, use the first fixture occurrence as the metadata representative. That choice has no effect on visible state or later ordering.
- A newer explicit `cancelled` status updates the retained row. Absent records and successful empty results do not change rows. Rejecting a poll preserves every row and the checkpoint.
- Polls gather and validate pages before beginning any poll write. Reconciliation against current rows, row updates and checkpoint advance share one SQLite write transaction. A rejected poll or confirmed rollback preserves committed values. If commit might have completed, reconcile using independent readback and the prior checkpoint for that scope. An unchanged checkpoint confirms no commit, an increment by one from the sole writer identifies the committed poll, and an unavailable or contradictory snapshot leaves the outcome unknown and the retry paused. A permitted retry starts at the initial query.

## Fixed acceptance fixture

Use one synthetic patient on 2030-01-15 UTC. `apt-1` starts booked at 09:00 with freshness 08:00, moves to 10:00 at 08:05, retains 10:00 with freshness 08:07, and ends cancelled at freshness 08:10. The late 09:30 observation has freshness 08:06. Choose opaque versions that sort out of update order. E01 also uses a separate source namespace for the same logical ID. [The specification](spec.md#user-scenarios--testing) defines which polls succeed or fail.
