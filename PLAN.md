# Product development plan

Each round completes one feature or repair. Future items are planned, not implemented claims.

## Current round

continue-implementation

## Roadmap

### continue-implementation — Continue implementation and resolve known failures

Status: done

Acceptance:
- Run checks, fix failures, and implement the next planned feature
- All 17 profiler counter extraction tests pass covering all #3504 formats
- All 25 triage API tests pass including profiler counter flows through create/get/export
- Non-profiler traces correctly have no risk (risk=none by design)
- Walk complexity scoring works with extracted counters

Implementation: `backend/app/services/profiler.py - extract_profiler_counters and compute_walk_complexity`, `backend/tests/test_profiler.py - 17 unit tests for all counter formats`, `backend/tests/test_triage_api.py - integration tests for profiler flows`

Tests: `backend/tests/test_profiler.py - all 17 tests pass`, `backend/tests/test_triage_api.py - all 25 tests pass`

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
