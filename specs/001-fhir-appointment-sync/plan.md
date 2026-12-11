# Implementation Plan — Offline FHIR R4 Appointment Sync

**Git branch** · `main` | **Spec-Kit feature** · `001-fhir-appointment-sync` | **Date** · 2026-12-10

**Spec** · [Feature specification](spec.md) | **Status** · Phase 1 design

## Summary

Build a reproducible command-line mirror of one synthetic patient's bounded FHIR R4 appointment search. A fixture adapter supplies pages to a reusable polling core. The core validates the entire search, reconciles versions by resource timestamp, and atomically commits the schedule and a scope-specific success checkpoint. A separate SQLite reader provides demo and test evidence. Epic's developer sandbox and SMART launch are deferred. Alpha acceptance is E01–E06.

## Technical Context

| Area | Plan |
| --- | --- |
| Language and environment | Python 3.11 for development and CI, `requires-python >=3.11`, and a `.python-version` targeting 3.11. Use `uv` and a checked-in `uv.lock` for locked tests in development or pre-provisioned CI. The validation recipe is portable to CI without adding a hosted pipeline. |
| Dependencies | Standard library at runtime, pytest in the development group. Keep the scaffold's reviewed Spec-Kit tooling in its separate environment so the product lock does not need the Bootstrapper's Git dependency. Preserve scaffold command entry points. |
| Storage | File-backed SQLite via `sqlite3`. One polling process per database and a fixed patient/window, with independent source namespaces. Use one transaction per accepted poll and one snapshot on a separate read connection for rows and checkpoint. The replay CLI uses temporary storage. |
| Testing | Tests first. Real local SQLite and synthetic pages for E01–E05, then a CLI/trace/readback test and outbound-network canary for E06. Keep starter regressions distinct from product evidence. |
| Platform and scope | Local macOS/Linux command-line workflow with an explicit Python 3.11 executable. One synthetic patient and a fixed UTC date window. A 20-page cap includes the initial page. |
| Performance | Near integration, record time to first useful feedback, total replay time and the environment. Compare initial feedback with the Constitution's 400 ms target where feasible and record any gap. These are observations. The page cap limits work per poll. |
| Constraints | No remote traffic, Epic account dependency, credentials, live payloads, upstream writes, paid service, deployment, broker, nxusKit or extra UI in Alpha. |

## Constitution Check

| Principle | Before research | After design |
| --- | --- | --- |
| Empathy and predictable interaction | Spec covers viewer and operator journeys, with pending Persona mappings and scoped Support/Admin diagnostics. | CLI and core contracts distinguish rejection from unknown commit outcome. Independent readback reconciles unknown outcomes before retry. Persona validation remains pending. |
| Responsive behavior and small core | Bounded local processing with a separate portable core. | Cap and thin fixture and CLI adapters are explicit. No unmeasured response or capacity claim. |
| Meaningful verification and safe exploration | E01–E06 run on fabricated data without external access. | Quickstart separates source-tree replay from cached locked test setup. Tests-first, independent readback, rollback, and an offline canary are scheduled. |
| Repeatable demonstration and lightweight maintenance | Native spec owns acceptance and native tasks will own progress. | Walkthroughs, grouped visuals, as-built references, and Flight Deck mappings are scheduled after their source behavior exists. Privacy, evidence scope and separate human acceptance are preserved. |

Design review found no Constitution exception. This check covers the plan. Product verification remains pending.

## Project Structure

### Design artifacts

- [Research decisions](research.md)
- [Data model](data-model.md)
- [CLI and sync contracts](contracts/offline-sync.md)
- [Offline validation quickstart](quickstart.md)

### Planned source layout

```text
.python-version
pyproject.toml
uv.lock
src/nxus_fhir_appointment_sync/
├── fhir.py          # Scoped fixture-page validation and projection
├── sync.py          # Source contract, bounded polling and reconciliation
├── store.py         # SQLite transaction boundary and independent readback
└── __main__.py      # Replay command and optional trace
fixtures/            # Fabricated FHIR R4 search pages
tests/
├── test_sync.py     # E01–E05 and transaction coverage
└── test_demo.py     # Preserve scaffold cases and add E06 separately
evidence/
└── synthetic-sync.jsonl
```

**Structure decision** · A single package keeps domain rules callable from tests and independent of the CLI and fixture retrieval. Document future setup in the README and link the walkthroughs. During Plan only the design and planning references change.

## Verification and handoff

1. Start with E01–E05 against fixture pages and a real temporary SQLite database. Use inert callable interfaces for the first failing tests and a complete in-process page source for US1. Use the file-backed fixture adapter to exercise real interruption in US2. Check whole-poll rollback and reconciliation when acknowledgement is lost, and confirm independent readback observes coherent snapshots. Cover the 20th terminal page and rejection before a 21st fetch. Exercise duplicate, stale, conflict and interrupted operations selected from the [transition scenario reference](../../reference/testing/transition-scenarios.md).
2. Add E06 before the replay command. Verify zero outbound attempts in the replay subprocess, independent committed-state readback, and trace and temporary-store behavior on success and handled failure. Use the [quickstart](quickstart.md) for the clean-copy baseline, then repeat the finished user-facing instructions on a clean copy. Run the starter unittest suite and both starter demos separately using the full quickstart commands. Record source revision/state, date, environment, scope and observed timing.
3. Once components are stable, draft independent as-built sections in parallel where their source and owners are disjoint. After integration, populate [code walkthrough](../../docs/internal/as-built/code-walkthrough.md) and [architecture](../../docs/internal/as-built/architecture.md) with real symbols and tests. Validate links, diagrams, date and reviewed source revision before handoff. Update [video notes](../../docs/internal/video-notes.md) with executed commands and observed limits once known.
4. In the Tasks stage, name native task IDs and dependencies for the [Flight Deck](../../docs/internal/flight-deck/README.md) and [walkthrough contract](../../tools/poc-docs/CONTRACT.md). The Flight Deck source paths already point to this feature. Verify that the Flight Deck parser resolves all seven native FR headings. Use the per-requirement task and scenario bindings in [tasks.md](tasks.md#native-requirement-and-success-criteria-bindings). Bind structured qualification evidence only when its revision, scope and artifact hashes can be verified. Keep narrative clean-copy receipts as supporting evidence. Native tasks remain the progress record.

### Flight Deck mapping to schedule

| Element | Native requirements and planned evidence |
| --- | --- |
| Functional | FR-002–FR-006 · Scoped parsing and mirror behavior demonstrated by E01–E05 |
| User experience | FR-001, FR-007 · CLI replay, independently read results and recovery in E04 and E06 |
| Safety and authority | FR-001, FR-002, FR-005, FR-006 · Scope checks, no external calls, no unintended state changes |
| Verification | FR-001–FR-007 · E01–E06 results with scenario, mode, date and source revision |
| Documentation and training | FR-007 · Six individual scenario guides, visual atlas and a representative synthetic trace |
| Repository readiness | FR-001, FR-007 · Clean-checkout offline reproduction, verified links and validation results |

Map capabilities for fixture ingestion, ordered mirror with recovery, and offline demo with evidence. Create one short source-traced guide for each of E01–E06 with native US/FR references and scenario anchors. Use reviewer test commands for E03 and E05 where no extra UI control exists. Group annotated terminal visuals by launch/replay, results/readback, and failure/recovery. Preserve clean captures and separate annotation layers, with provenance, dimensions, hashes, alt text and privacy review. Keep a flow unverified and non-executable when a required capture or real reviewed source revision is unavailable. Use concrete gap references and omit unproven controls. Use the same safely scoped output for pending Support/Admin coverage. Keep private intake source paths out of public guide and catalog references.

After implementation and documentation integration, run the bundled Flight Deck self-check, doctor, generation and latest checks, then the project walkthrough checker with verified Python 3.11. Inspect actual captures, navigation, privacy and behavior. Record any unavailable scenario or provenance as a gap. Structural checks alone cannot qualify a workflow or establish human acceptance. No E07/E08, Epic access or SMART launch work belongs to Alpha's Tasks.
