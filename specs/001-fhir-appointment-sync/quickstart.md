# Quickstart Validation — Offline Replay

**Status** · Planned acceptance procedure. Run after implementation. Use outbound networking blocked and no project or Epic credentials.

## Offline replay from source

From a clean checkout or explicitly labeled clean copy, set `FHIR_PYTHON` to an already installed absolute Python 3.11 path. `uv` and a dependency cache are optional for this replay.

```sh
FHIR_PYTHON=/absolute/path/to/python3.11
"$FHIR_PYTHON" --version
```

Confirm the interpreter reports `3.11.x`, then run both replay variants.

```sh
PYTHONPATH=src "$FHIR_PYTHON" -B -m nxus_fhir_appointment_sync replay
FHIR_TRACE_DIR="$(mktemp -d)"
PYTHONPATH=src "$FHIR_PYTHON" -B -m nxus_fhir_appointment_sync replay --trace "$FHIR_TRACE_DIR/replay.jsonl"
```

Review the requested synthetic trace. To clean up the scratch output, remove `replay.jsonl` from that new directory and remove the now-empty directory. The CLI handles its temporary database after success or a handled failure.

## Locked offline tests

In development or CI, use that same verified interpreter. Provision locked pytest and build artifacts before disconnecting. An unavailable offline cache is a setup gap.

```sh
uv sync --offline --locked --no-python-downloads --python "$FHIR_PYTHON"
uv run --offline --locked --no-python-downloads --python "$FHIR_PYTHON" pytest -q tests/test_sync.py
uv run --offline --locked --no-python-downloads --python "$FHIR_PYTHON" pytest -q
```

| Scenarios | Expected observation |
| --- | --- |
| E01–E02 | One row per source and logical ID. The 09:00 booking moves to 10:00. Replays create no extra row, and the late 09:30 revision leaves the row at freshness 08:07. |
| E03, E05 | Conflict and invalid-search cases reject the complete poll. Independent readback shows the prior rows and checkpoint together. |
| E04 | Interruption after page one leaves the 10:00 booking and old checkpoint. Retry from the first page yields one cancelled row and a new checkpoint together. A complete empty poll keeps the cancelled row. If a commit outcome is unknown, reconcile using the prior checkpoint and independent readback before retrying. |
| E06 | Replay exits 0 with the expected transitions. The child-process canary observes zero outbound attempts, trace observations agree with independent readback, and the run without `--trace` writes no trace. An existing requested trace stays unchanged and produces a safe nonzero exit. |

Keep one sanitized representative trace after feature verification. Repeat the finished user-facing instructions from a clean checkout or labeled clean copy before recording E06 documentation as verified. The [specification](spec.md#success-criteria) defines acceptance and the [CLI contract](contracts/offline-sync.md#command-line) defines exit and trace behavior. Epic validation remains deferred.

## Starter regressions

Run separately and record as scaffold checks.

```sh
PYTHONPATH=src "$FHIR_PYTHON" -m unittest discover -s tests -v
PYTHONPATH=src "$FHIR_PYTHON" -m poc_demo --scenario success
PYTHONPATH=src "$FHIR_PYTHON" -m poc_demo --scenario failure
```
