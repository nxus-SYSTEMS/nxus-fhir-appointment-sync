# Tasks — Offline FHIR R4 Appointment Sync

**Feature** · `001-fhir-appointment-sync` · 2026-12-10

**Inputs** · [Spec](spec.md), [Plan](plan.md), [Research](research.md), [Data model](data-model.md), [Contracts](contracts/offline-sync.md), [Quickstart](quickstart.md)

**Scope** · Alpha is offline and runs on fabricated FHIR R4 fixtures. Epic sandbox scenarios E07–E08 and SMART launch are deferred.

**Format** · Repository-relative file paths. `[P]` marks work that can proceed in parallel after its stated dependencies, with one owner per file. Keep product tests first. An unavailable tool or a syntax error does not establish a meaningful red result.

## Phase 1 — Setup

- [ ] T001 [P] Pin development and CI-compatible validation to Python 3.11 in `.python-version`, `pyproject.toml`, and `uv.lock`. Keep runtime dependencies in the standard library, place pytest in the product development group, and keep the scaffold’s optional Git dependency in the separate reviewed Spec-Kit tooling profile. Preserve scaffold entry points. Verify the explicit interpreter and locked offline recipe for development and pre-provisioned CI without adding hosted CI.
- [ ] T002 [P] Create `src/nxus_fhir_appointment_sync/__init__.py` and inert callable interfaces in `src/nxus_fhir_appointment_sync/fhir.py`, `src/nxus_fhir_appointment_sync/sync.py`, and `src/nxus_fhir_appointment_sync/store.py`. Give each exercise a deliberate unimplemented result so tests can import and invoke the APIs before adding domain or storage behavior. Leave the replay CLI for US3.

## Phase 2 — Foundational fixtures and contract tests

- [ ] T003 Create fabricated searchset pages in `fixtures/booking-0900.json`, `fixtures/move-1000.json`, `fixtures/freshness-1000.json`, `fixtures/late-0930.json`, `fixtures/cancellation-page-1.json`, `fixtures/cancellation-page-2.json`, and `fixtures/empty.json`. Use one synthetic patient on 2030-01-15 UTC, `apt-1`, explicit match modes, fixture-local continuation tokens, times 08:00/08:05/08:07/08:06/08:10 for resource freshness, and opaque versions with a different sort order. Depends on T001, T002.
- [ ] T004 Write scoped-page, SQLite rollback and readback tests in `tests/test_sync.py`, then use the inert interfaces to establish red results. Cover exact `participant.actor.reference`, half-open UTC dates, supported statuses, unknown or missing search modes, malformed continuations, non-match entries and error/fatal outcomes. Assert mismatched patient/window scope is refused, snapshot reads cannot mix older rows with a newer checkpoint, and the observed row and checkpoint agree after both rollback and simulated lost commit acknowledgement. Verify that an outcome still unknown after readback cannot trigger a retry. Depends on T003.

## Phase 3 — US1 · Keep the local schedule correct (P1)

**Goal** · Show a correct schedule despite repeated or out-of-order observations.

**Independent test** · E01–E03 use synthetic pages and a fresh file-backed local store. Replay keeps one row per identity, the move lands at 10:00 with freshness 08:07, and unordered changes leave both the committed row and checkpoint unchanged.

### Tests first

- [ ] T005 [US1] Add failing E01–E03 tests to `tests/test_sync.py` with an in-process `SearchSource` that supplies complete synthetic pages. Cover replay within and across polls, isolated sources with the same logical ID, freshness-only updates, stale 09:30 and 09:00 records, and equal, missing or incomparable timestamps. Include an undated first observation and permuted same-poll contradictory entries. Depends on T004.

### Implementation and verification

- [ ] T006 [US1] Implement scoped fixture searchset validation and normalization in `src/nxus_fhir_appointment_sync/fhir.py`. Compare the exact relative `participant.actor.reference`, require `booked` or `cancelled`, and require a valid UTC-normalized `[start, end)` window and scoped appointment start. Validate entry modes and continuations, reject malformed or fatal responses, and normalize only losslessly comparable `meta.lastUpdated` instants. Pass through the opaque version. Depends on T005.
- [ ] T007 [US1] Implement the file-backed mirror and independent reader in `src/nxus_fhir_appointment_sync/store.py`. Persist one normalized patient/window binding per store and preserve separate source namespaces. Key rows by source namespace, type and logical ID, with optional usable freshness and associated opaque version. Scope the checkpoint by source, patient and both window bounds. Start the sequence at 1 and commit it with row changes. Read rows and checkpoint in one snapshot on a separate connection. Distinguish confirmed rollback from an outcome that needs reconciliation. Depends on T006.
- [ ] T008 [US1] Implement the poll contract in `src/nxus_fhir_appointment_sync/sync.py`, consuming complete baseline pages from the in-process source. Validate observations across those pages and against the committed row, reject conflicting unordered changes, choose the freshest comparable projection, and retain newer freshness on identical projections. Use fixture order only for equivalent first-insert metadata ties. Reject scope mismatches before fetch, and require readback against the prior checkpoint before retrying an uncertain commit. Depends on T007.
- [ ] T009 [US1] Run the foundational checks and E01–E03 using the complete in-process source in `tests/test_sync.py` and the locked offline test environment. Verify scope handling, row counts, freshness, rejection results, snapshot coherence and uncertain-commit reconciliation. Depends on T008.

## Phase 4 — US2 · Recover from an interrupted search (P1)

**Goal** · Preserve the last complete schedule through broken or invalid paging, then apply an explicit newer cancellation atomically.

**Independent test** · For E04–E05, seed a known local 10:00 booking and checkpoint. Verify interrupted, invalid, retried and empty results through a separate reader using fabricated pages.

### Tests first

- [ ] T010 [US2] Add E04–E05 integration tests in `tests/test_sync.py` through the actual fixture source boundary. Establish red results for new paging/recovery behavior and carry forward already-passing parser and transaction tests as regressions. Interrupt retrieval after the cancellation first page, assert restart at the initial query, and verify a successful empty poll retains the cancelled row. Exercise wrong-patient and out-of-window matches, malformed pages or matches, unknown or out-of-source tokens, cycles, terminal page 20 and rejection before page 21. Depends on T009.

### Implementation and verification

- [ ] T011 [US2] Implement `SearchSource.first(scope)` and `SearchSource.next(token)` for local fixtures in `src/nxus_fhir_appointment_sync/fhir.py`. Resolve only declared contained tokens, report invalid targets safely, and support deterministic interruption during page retrieval. Depends on T010.
- [ ] T012 [US2] Complete bounded page collection and recovery in `src/nxus_fhir_appointment_sync/sync.py`. Detect repeated tokens and continuation after page 20, counting the initial page. Validate all pages before poll writes. Start a permitted retry from the initial query, commit explicit newer cancellation with its checkpoint, and retain existing rows on empty success while advancing the success sequence. Depends on T011.
- [ ] T013 [US2] Run all E01–E05 and transaction tests in `tests/test_sync.py` with the locked offline environment. Verify post-failure readback preserves both values, then verify the retry commits both together. Depends on T012.

## Phase 5 — US3 · Reproduce the demo offline (P1)

**Goal** · Run a documented, zero-network fixture replay with independent readback and an optional short trace.

**Independent test** · E06 starts from a clean checkout with verified Python 3.11, no credentials and blocked outbound networking. Check the expected scenario and exit status, independent readback, and requested versus omitted trace behavior.

### Tests first

- [ ] T014 [US3] Add E06 replay subprocess tests in `tests/test_demo.py` alongside preserved starter cases. Capture the initial nonzero result from the missing CLI contract with a working interpreter. Check transitions, independent SQLite readback, temporary-store cleanup on success and handled failure, optional trace output, and safe nonzero exit without overwriting an existing trace. Instrument the replay child process, or its process boundary, to detect connection attempts even when networking is blocked. Depends on T013.

### Implementation and verification

- [ ] T015 [US3] Implement `python -m nxus_fhir_appointment_sync replay [--trace PATH]` in `src/nxus_fhir_appointment_sync/__main__.py`. Use temporary SQLite with independent readback and clean up after success or handled failure. Distinguish expected interruption, unknown commit, and other unexpected results. Return a safe nonzero trace failure while keeping existing files and reporting any committed poll accurately. Write one bounded synthetic JSON Lines trace only to a fresh requested output, with no credentials, endpoints or live payloads. Depends on T014.
- [ ] T016 [US3] Run E06 in `tests/test_demo.py` and exercise both source-tree replay variants from the [quickstart](quickstart.md), without installing the product. Verify the subprocess made zero outbound attempts, cancellation followed safe recovery, output agrees with independent readback, an existing trace is preserved, and handled failure cleans temporary storage. Depends on T015.

## Phase 6 — Integration, documentation and handoff

- [ ] T017 Run the [quickstart](quickstart.md) and E01–E06 on a clean checkout or labeled clean copy with verified Python 3.11 and a provisioned locked offline cache. Separately run `PYTHONPATH=src "$FHIR_PYTHON" -m unittest discover -s tests -v`, `PYTHONPATH=src "$FHIR_PYTHON" -m poc_demo --scenario success`, and `PYTHONPATH=src "$FHIR_PYTHON" -m poc_demo --scenario failure`. Record commands, modes, results, date, environment, source revision/state, time to first useful feedback and total replay time, and applicable gaps in `docs/internal/flight-deck/offline-validation.md`. Assess the 400 ms feedback target where feasible. Keep one sanitized `evidence/synthetic-sync.jsonl`. Depends on T016.
- [ ] T018 [P] Update `README.md`, `docs/user/getting-started.md`, `docs/user/recovery.md`, `docs/walkthrough.md`, and `docs/internal/demo.md` with the verified offline run, interruption, and cleanup. Provide a presenter walkthrough of at most five minutes for the core and recovery paths. Keep a working README contents index and describe the deferred sandbox and SMART launch. Depends on T017.
- [ ] T019 [P] Populate `docs/internal/as-built/code-walkthrough.md` from integrated files, actual symbols and behavior tests. Include one small offline team-review exercise and stamp date and reviewed source revision, or record the revision gap. Depends on T017.
- [ ] T020 [P] Populate `docs/internal/as-built/architecture.md` from the integrated CLI, parser, core, store and adapter. Describe persistence/reset limits and add accurate component and recovery diagrams with explanatory text. Stamp date and reviewed source revision, or record the revision gap. Depends on T017.
- [ ] T021 [P] Verify that the Flight Deck parser in `tools/aeos-dashboard/lib/aeos_dashboard/poc_input.rb` resolves all seven native FR headings in `specs/001-fhir-appointment-sync/spec.md` and that each binding in this file resolves to the intended task and acceptance IDs. Depends on T017.
- [ ] T022 [P] Author individual offline guides in `docs/user/walkthroughs/e01-replay.md`, `docs/user/walkthroughs/e02-freshness.md`, and `docs/user/walkthroughs/e03-conflict.md`. Use the US1 and FR links, scenario-specific launch and results, numbered synthetic samples, readback, recovery and cleanup. Use reviewer test commands where the CLI has no separate control. Depends on T018.
- [ ] T023 [P] Author individual offline guides in `docs/user/walkthroughs/e04-interruption.md` and `docs/user/walkthroughs/e05-invalid-search.md`. Use the US2 and FR links and show rejected polls, scope and cap diagnostics, independent readback, safe recovery and cleanup. Use reviewer test commands where needed. Depends on T018.
- [ ] T024 [P] Author the individual E06 guide in `docs/user/walkthroughs/e06-offline-demo.md`. Link US3 and relevant FRs, cover Step 0 setup and Step 1 launch, then replay, trace review, independent readback, cleanup and limits. Depends on T018.
- [ ] T025 Collect and review local synthetic terminal captures under `assets/ui/walkthroughs/`, record them in `assets/ui/walkthroughs/manifest.json`, and link the six guides and `docs/user/walkthroughs/visual-atlas.md`. Group controls by launch/replay, result/readback and failure/recovery. Preserve clean originals, separate annotations, alt text, dimensions, hashes and reviewed source provenance. Label schematics explicitly. Record unavailable capture or revision gaps and leave those controls unqualified. Depends on T022, T023, T024.
- [ ] T026 [P] Write scenario and role coverage checks in `tests/test_walkthrough_contract.py` before populating `docs/user/walkthroughs/catalog.json` with the six E01–E06 flows. Use native US/FR IDs, consecutive Step 0/1 headings, required guide fields and point-of-use visuals on interactive steps. For missing captures or reviewed source identity, mark the flow `unverified` and `not-executable`, supply concrete gap references and omit unproven controls. Keep private intake out and retain pending Support/Admin mapping. Depends on T021, T025.
- [ ] T027 [P] Bind the native task, requirement and capability IDs and all six elements in `docs/internal/flight-deck/project.yaml` using the mappings below. Keep `docs/internal/flight-deck/offline-validation.md` as narrative evidence. Only reference structured qualification records with verified scenario scope, date, real source revision, scope hashes and matching artifact hashes. Leave missing or unreconciled evidence pending and keep human acceptance independent. Depends on T017, T021, T025.
- [ ] T028 Repeat finalized README and user walkthrough commands from a clean copy for E06 and run the locked `tests/test_walkthrough_contract.py` tests. Verify actual flows, source/date stamps, diagrams, navigation and image provenance/readability/privacy. Update the narrative in `docs/internal/flight-deck/offline-validation.md` and bind schema-valid evidence in `docs/internal/flight-deck/project.yaml` only when its reviewed revision and hashes are available. Run `ruby --disable-gems tools/aeos-dashboard/poc-self-check`, `ruby --disable-gems tools/aeos-dashboard/poc-flight-deck doctor`, `ruby --disable-gems tools/aeos-dashboard/poc-flight-deck generate`, `ruby --disable-gems tools/aeos-dashboard/poc-flight-deck latest`, and `"$FHIR_PYTHON" tools/poc-docs/check_walkthroughs.py --root . --catalog docs/user/walkthroughs/catalog.json`. Record actual gaps, structural results and workflow verification separately. Depends on T019, T020, T026, T027.
- [ ] T029 Finalize `docs/internal/persona-story-test-index.md`, `docs/internal/video-notes.md`, `docs/internal/ui-assets.md`, and `docs/product/next-steps.md` with verified links, explicit pending Persona and Support/Admin coverage, visual provenance and deferred Epic, SMART and optional UI refinement. Keep the [backlog](../../docs/product/backlog.md), [roadmap](../../docs/product/roadmap.md) and [sprint plan](../../docs/product/sprint-planning.md) current or explicitly deferred. Recheck links and privacy after these final edits. Link a reviewed milestone only if it exists under current authorization. Depends on T028.

### Native requirement and success criteria bindings

| Native ID | Implementation task IDs | Scenario and verification task IDs |
| --- | --- | --- |
| FR-001 | T001, T003, T015 | E06 · T014, T016, T017, T028 |
| FR-002 | T006, T011, T012 | E05 · T004, T010, T013 |
| FR-003 | T007, T008 | E01 · T005, T009 |
| FR-004 | T006, T008 | E02–E03 · T005, T009 |
| FR-005 | T007, T008, T011, T012 | E03–E05 · T004, T005, T010, T013 |
| FR-006 | T012 | E04 · T010, T013 |
| FR-007 | T007, T015, T018 | E06 and recovery readback · T014, T016, T017, T028 |
| SC-001 | T007, T008 | E01–E02 · T005, T009 |
| SC-002 | T006, T007, T008, T012 | E03, E05 · T004, T005, T010, T013 |
| SC-003 | T007, T011, T012 | E04 · T010, T013 |
| SC-004 | T015, T018 | E06 · T014, T016, T017, T028 |

Use the FR rows for native Flight Deck requirement mappings. SC rows trace testable outcomes in this task list.

### Flight Deck bindings for T027

| Element | Native FRs | Task and evidence anchors |
| --- | --- | --- |
| Functional | FR-002–FR-006 | T003–T013 · E01–E05 and independent SQLite readback |
| User experience | FR-001, FR-007 | T014–T018 · E04 recovery and E06 replay and trace |
| Safety and authority | FR-001, FR-002, FR-005, FR-006 | T004, T010–T017 · bounded reads, failure checks and zero outbound attempts |
| Verification | FR-001–FR-007 | T009, T013, T016, T017 · actual offline results |
| Documentation and training | FR-007 | T018, T022–T026 · six guides, the atlas, trace and catalog |
| Repository readiness | FR-001, FR-007 | T001, T017–T020, T028 · repeatable environment and reviewed evidence |

Use the task and evidence anchors to bind relevant requirement rows in the native config. The record of implementation progress stays in this file.

## Dependencies & Execution Order

- **Setup and foundation** · T001 and T002 can start together. Integrate both before T003 and T004.
- **US1 → US2 → US3** · T009 confirms E01–E03 before recovery work. T013 confirms E01–E05 before E06, and T014 establishes a failing E06 before the CLI is built. All three stories can be validated independently with their own initial local state.
- **Handoff** · Start documentation and mappings only after their stated gates. Validate the combined documents, diagrams, mappings and visual evidence in T028 before closing T029. The as-built stubs impose no prerequisite on implementation.

### Parallel examples

- US1, US2 and US3 share the core and test environment. Keep core test/implementation changes sequential where they write the same files. After verification, T022, T023 and T024 can draft each story's guides in parallel using disjoint files and stable evidence.
- T018–T020 have disjoint document targets. T021 reads the existing native spec and task bindings. T026 and T027 can run together after their inputs stabilize. Give T025 one capture and manifest owner, then verify the combined result before handoff.

## Implementation Strategy

Deliver the local ordering slice first, followed by recovery and the reproducible offline replay. Alpha acceptance includes all three P1 stories and E01–E06. If a later review is useful, reuse adequate independent evidence and follow [adversarial review guidance](../../docs/internal/reviews/adversarial-review.md) without making it an extra Alpha gate. Any later Epic activity requires separate authorization.
