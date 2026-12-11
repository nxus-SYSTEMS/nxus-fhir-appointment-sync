# Feature Specification — Offline FHIR R4 Appointment Sync

**Project** · `nxus-fhir-appointment-sync`

**Feature branch** · `main`

**Created** · 2026-12-10

**Status** · Draft

**Input** · Imported project brief, requirements and acceptance scenarios, and build plan. See the [intake index](../../docs/product/RFP/README.md) for provenance. The original documents are kept in the local Git-ignored intake.

## User Scenarios & Testing

### User Story 1. Keep the local schedule correct (P1)

As a demo viewer, I want to see one correct appointment after repeated or out-of-order results so I can tell whether the local mirror keeps the schedule current.

**Persona** · Demo viewer, selection pending.

**Origin and scope** · Story wording inferred from the project brief and supplied E01–E03. Required for Alpha.

**Independent test** · Run the single-appointment sequence against a fresh local mirror and verify committed rows and freshness after each poll.

1. **E01.** Given synthetic appointment `apt-1` booked at 09:00, when it is repeated within one poll and again in another poll, then the mirror contains one row at 09:00 for that source. The same ID from a different source has its own row.
2. **E02.** Given the booking at 09:00 with a resource timestamp of 08:00, when a move to 10:00 arrives with timestamp 08:05, an identical 10:00 projection arrives with timestamp 08:07, and a late 09:30 revision arrives with timestamp 08:06, then there is one row at 10:00 with freshness through 08:07. Replaying the older 09:00 copy also leaves the row at 10:00.
3. **E03.** Given the committed 10:00 row, when different projections arrive in separate polls with an equal timestamp or without a usable timestamp, then each poll reports an unresolved conflict and independent readback shows that both the row and last successful checkpoint are unchanged.

### User Story 2. Recover from an interrupted search (P1)

As a demo operator, I want an incomplete search to leave the last good schedule available so I can safely repeat the search and show when a cancellation actually takes effect.

**Persona** · Demo operator, selection pending.

**Origin and scope** · Story wording inferred from the project brief and supplied E04–E05. Required for Alpha.

**Independent test** · Start from a committed 10:00 booking and interrupt a multi-page search after its first page. Read the mirror and checkpoint through a separate reader before retrying, after retrying, and after a successful empty search.

1. **E04.** Given the booked 10:00 row and its checkpoint, when page one returns a `cancelled` revision with resource timestamp 08:10 and the fetch is interrupted before page two, then the booking and old checkpoint are still visible. When a retry starts from the initial query and finishes, independent readback shows one cancelled row and the new checkpoint together. A subsequent successful empty search leaves the cancelled row in place.
2. **E05.** Given a committed schedule and checkpoint, when a poll returns a wrong-patient match, an out-of-window match, a malformed page or match, a repeated pagination link, or more pages than the documented cap, then each variant rejects the poll and leaves the schedule and checkpoint unchanged.

### User Story 3. Reproduce the demo offline (P1)

As a demo operator, I want to run the full scenario from a fresh checkout and review a short trace so I can show the result without an account or network connection.

**Persona** · Demo operator, selection pending.

**Origin and scope** · Story wording inferred from the project brief, build plan and supplied E06. Required for Alpha.

**Independent test** · Follow the documented command-line procedure in a fresh checkout with network access blocked and credentials absent.

1. **E06.** Given a fresh checkout with the documented local prerequisites, when the operator runs the complete fixture demo offline and requests a trace, then the walk-through and trace show the 09:00 booking, move to 10:00, rejected or interrupted poll, safe replay and final cancellation. The displayed rows and checkpoint come from independent committed-state readback. The demo makes zero outbound connection attempts, removes temporary storage after success or a handled failure, and writes the trace only when requested. An existing trace remains unchanged if selected as the output path.

### Edge Cases

- A matching appointment at the date-window start is eligible. The end is excluded. Invalid or out-of-scope matches fail the poll.
- A first observation may have no usable resource timestamp. A later change needs a comparable timestamp on both observations to establish order. Equal, missing or incomparable timestamps paired with a changed projection cause an unresolved conflict.
- Identical visible fields leave the schedule unchanged. A verified newer resource timestamp still advances the stored freshness, so a late intermediate revision cannot displace the row.
- Empty or partial results carry no deletion or cancellation signal. Only an explicitly returned, newer cancelled status can cancel a committed booking.

### Support/Admin coverage

Persona mapping and a separate support story are pending. The intake calls for poll outcomes, safe recovery guidance and independent readback. E03–E06 cover those Alpha behaviors. No admin console or new permissions are in scope.

## Requirements

### Functional Requirements

- **FR-001**: Offline operation. Alpha MUST run locally from the command line with fabricated FHIR R4 search-page fixtures, one synthetic patient and a fixed date window. Normal verification MUST work offline. Alpha requires zero outbound calls, accounts, credentials, paid services, cloud infrastructure, brokers or nxusKit dependencies.
- **FR-002**: Scope validation. The mirror MUST accept only FHIR R4 Appointment search matches whose participant references include the requested patient and whose appointment start is in the half-open window `[start, end)`. An out-of-scope or malformed match or page MUST fail the poll. The mirror MUST avoid implicit reads of linked records. Alpha uses the fixed synthetic patient and date window even when testing separate source namespaces.
- **FR-003**: Stable identity. The mirror MUST keep a minimal local projection keyed by configured source namespace, resource type and logical ID. Replays MUST preserve one row per key and equal IDs from different sources MUST stay separate.
- **FR-004**: Record ordering. The mirror MUST treat source version as opaque and compare only usable `meta.lastUpdated` timestamps for the same source and appointment. A newer change MUST replace an older projection. An older change MUST leave the committed row intact. An identical normalized projection MUST leave visible fields intact and MUST retain any verified newer freshness timestamp. A changed projection with equal, missing or incomparable timestamps MUST report an unresolved conflict and fail the poll. A first observation MAY be displayed without a usable timestamp.
- **FR-005**: Complete polls and recovery. The mirror MUST validate a complete, bounded set of pages before making changes visible. It MUST reject repeated pagination links and enforce a finite documented page cap. Schedule changes and the last successful checkpoint MUST become visible together, including in independent readback. A poll rejected or interrupted before commit MUST preserve both prior values. If commit may have completed but its outcome is unavailable, the operator MUST reconcile the row and checkpoint before retrying. Any retry MUST begin with the initial query.
- **FR-006**: Explicit cancellation. The mirror MUST retain a row when a newer, explicitly returned `cancelled` status is accepted. Missing appointments, empty results and incomplete results MUST NOT be interpreted as cancellation or deletion.
- **FR-007**: Reproducible evidence. The operator MUST be able to independently read committed rows and the checkpoint, and see poll outcomes and appointment dispositions in a concise synthetic trace. The project MUST supply a fresh-checkout procedure, a short presenter walkthrough and one representative synthetic trace. The default demo store MUST be temporary, and a run MUST write a trace only when requested. Diagnostics MUST exclude credentials and raw live payloads.

### Key Entities

- **Search scope** · Configured source namespace, requested patient and fixed appointment-start window.
- **Appointment projection** · Stable source, resource type and logical ID, with the schedule fields needed for the demo, the opaque source version when present, and resource freshness when usable. Appointment start, resource timestamp and source version represent separate values.
- **Poll and checkpoint** · One bounded attempt to read a complete search and the separately readable marker of the last committed success. Poll dispositions explain what changed, stayed the same, or could not be ordered.

## Success Criteria

### Measurable Outcomes

- **SC-001 · Replay and ordering (E01–E02).** Each source retains one row for `apt-1` across duplicates. After the ordered move, freshness-only update and late revisions, the readback shows one 10:00 row at freshness 08:07 for the demonstrated source.
- **SC-002 · Safe failure (E03, E05).** Every conflict and invalid-search variant produces an observable rejection and zero changes to the two independently read values, the committed schedule and last-successful checkpoint.
- **SC-003 · Recovery and cancellation (E04).** The interruption preserves the 10:00 booking and old checkpoint. One successful full retry shows one cancelled row and the new checkpoint together. An empty search preserves that row.
- **SC-004 · Offline reproduction (E06).** The complete fresh-checkout walkthrough uses zero credentials and makes zero outbound requests. Independent readback and the requested trace show the expected transitions and final state.

## Assumptions

- The fixed acceptance fixture uses one synthetic patient and appointment `apt-1` on 2030-01-15. Times are UTC. The four principal resource timestamps are 08:00, 08:05, 08:07 and 08:10. The late revision uses 08:06. Version strings deliberately sort differently from update order.
- Alpha supports one polling process per local store. It is a bounded read-only demonstration with fabricated data. Upstream writes, real patient data, production systems, clinical recommendations, certification claims, a daemon, server deployment and a separate UI are outside Alpha. The mirror offers no guarantee of a point-in-time upstream snapshot or complete change capture. The separate broker Retry Lab remains independent.
- **Deferred · Planned read-only Epic developer sandbox check.** Connectivity is unverified. Any future check is opt-in and requires separate authorization, verified no-cost non-production access, an approved test client and user context, a read/search scope, and an Epic-provided test patient and date window with a known appointment. E07 and E08 do not gate Alpha. SMART launch is a separate later phase.
  - **E07 · Local test double, future phase.** Given a foreign-origin or out-of-base page, a redirect, expired or unauthorized access, or a transient failure, the future read adapter must refuse unsafe pages and redirects, avoid forwarding credentials, stop on access failures, reject paging cycles, and cap traversal at 20 pages. Transient failures are eligible for at most three total attempts with backoff within a documented deadline. A failed fetch must preserve the last-successful checkpoint. Sensitive material must stay out of command arguments, logs, traces and repository files.
  - **E08 · Separately authorized sandbox read, future phase.** With the prerequisites satisfied, read a known test appointment and repeat the same bounded read while the fixture is stable. Record only a sanitized result, observed FHIR R4 shape and stable count. Unavailable access, missing scope, no known appointment or changing data leaves the check blocked or inconclusive. A successful check would qualify only that sandbox read path. The check cannot assume a last-updated query filter, change feed, stable paging snapshot or upstream booking guarantee.
