# Contracts — Offline Replay and Local Sync

**Status** · Phase 1 design. Planned entry points for [E01–E06](../spec.md#user-scenarios--testing).

## Command line

```text
python -m nxus_fhir_appointment_sync replay [--trace PATH]
```

- Runs the fixed synthetic scenario from the repository checkout. Requires a verified local Python 3.11 interpreter. Uses a private temporary SQLite file for the run and removes it after success or a handled failure.
- Prints a concise account of poll outcomes, recovery, independently read rows, and the final checkpoint. Operators can distinguish the expected interrupted poll, a known rejection, and a possible commit whose outcome needs reconciliation. Exit 0 means the expected synthetic sequence completed. A bad invocation, unexpected failure or trace-write failure returns a nonzero status with a safe diagnostic. A trace failure does not relabel an already committed poll.
- If `--trace` is present, writes one synthetic JSON Lines file at the requested fresh output path. Refuse an existing output path and preserve its contents. Omitting the option writes no trace file. Events include a scenario/step ID, poll outcome, disposition or reason, and independent observation of the relevant row and checkpoint. Include only the limited synthetic projection needed to understand the result.
- The replay makes zero remote calls. It takes no credential, endpoint or application-account inputs.

## Fixture source and reusable core

| Boundary | Contract |
| --- | --- |
| `SearchSource.first(scope)` | Gets the initial page for a known scope or reports a fetch failure. |
| `SearchSource.next(token)` | Resolves one fixture-local token or reports a fetch failure. No external references are dereferenced. |
| `poll(source, scope, store)` | Validates the complete bounded search, reconciles observations and reports committed, rejected or unknown. Confirmed rejection exposes no changes. For unknown commit, reconcile the scope's rows and checkpoint before retry. |
| `store.readback(scope)` | Reads scoped rows and checkpoint in one snapshot on a separate SQLite connection. A configured scope with no successful poll has an empty view and absent checkpoint. Reject a patient/window outside the initialized store binding. |

The fixture adapter supplies FHIR R4 `Bundle` searchset pages. Alpha's fixture subset uses explicit `search.mode = match` for Appointment matches and treats recognized non-match entries as non-candidates without following their references. Error or fatal outcome entries reject the poll. Unknown or omitted entry modes, broken page shapes, malformed matches, and ambiguous continuations reject the poll. Alpha's fixtures use exact relative `Patient/...` references and the documented `booked` and `cancelled` statuses. Unsupported fixture statuses reject the poll with a safe diagnostic. A complete empty page with no matches is valid. At most one nonempty declared fixture token is allowed. A missing target, escaping token, or token outside the fixture source fails the fetch. The [page cap and ordering policy](../research.md) and [data model](../data-model.md) define the remaining bounds and transitions.
