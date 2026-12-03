# Developer feature-flag upgrade plan

## Current state

This repository retains the feature-flag API and its PostgreSQL schema. The
deployment was archived on 2026-11-18. CI tests the retained implementation
and builds its image from locked Python dependencies.
[Runtime and reactivation guide](runtime.md)

## Gate evidence

- [BOO-155: templates and boundary checks independent of product source](gates/BOO-155-template-independence.md)
  — `scripts/check_independence.py` (in `scripts/check.sh`) and
  `fixtures/gates/template-independence.json`. Owner decision accepted 2026-10-16; merge-blocking branch protection is still a follow-up.

## Backlog

- Verify the retained API release in a staging environment if reactivation
  is approved. Exercise tenant isolation, version conflicts and rollback with
  disposable data.
- Check ownership updates with the paired Book Platform registry and Ops CLI
  bootstrap revisions.
- Keep the schema and its hash aligned with the canonical backend-core contract.

## Historical evidence from the boundary split

- `schema/book-platform.contract.v1.schema.json.sha256` pins the canonical
  schema digest; `scripts/check_schema_pin.py` fails on drift (and, with
  `--canonical`, compares with a local backend-core checkout). It runs in
  `scripts/check.sh` and as its own CI step.
- `scripts/check_registry_alignment.py --solo-empire PATH` checked the old
  contract against the retired registry. Developer revision `45c22ab`
  retained that historical contract.
- `tests/test_drift_checks.py` covers both checks offline.
- Registry alignment verified read-only against `solo-empire` `5b43c85`: no
  field drift and no missing source paths.

## Done in pass 1

- `contract.json`: registry-aligned `capabilities`, `depends_on`,
  `source_paths`, `source_status`, `migration_gates`, and an `interfaces` list
  derived from the current source.
- `schema/book-platform.contract.v1.schema.json` plus a dependency-free
  validator in `scripts/check.py` (schema, README/contract agreement,
  interface documentation, placeholder and path-traversal checks).
- `tests/test_contract_check.py` (19 tests) and `.github/workflows/check.yml`.
- `docs/CONTRACT-SURFACE.md` documenting the owned and consumed interfaces.
