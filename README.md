# platform-developer

`Developer` platform boundary for the Book Platform portfolio.

## Scope

This repository owns the workspace feature-flag API and its PostgreSQL schema.
The Railway deployment and Gateway route were archived on 2026-11-18. The
retained service builds and runs in local and CI fixtures. Shared CI workflows
and scaffold tooling have their own repositories.
[Reusable CI](https://github.com/bookchaowalit/platform-ci-workflows) · [Ops CLI](https://github.com/bookchaowalit/platform-ops-cli)

## Boundary

- Owner: `bookchaowalit-backend`
- Repository: `platform-developer`
- Target remote: `https://github.com/bookchaowalit-backend/platform-developer.git`
- Contract: `book-platform.contract.v1`
- Status: `pilot` for the retained runtime
- Data owner: `platform-developer`

The versioned HTTP API uses workspace-scoped JWTs from Identity. The published
repository boundary stays active and the online systems registry records the
archived deployment.

## Local verification

Run from this repository (Python 3.11+, no third-party packages):

```bash
bash scripts/check.sh
```

The check validates `contract.json` against
[`schema/book-platform.contract.v1.schema.json`](schema/book-platform.contract.v1.schema.json),
confirms that the README and [`docs/CONTRACT-SURFACE.md`](docs/CONTRACT-SURFACE.md)
agree with the contract, and runs the unit tests in `tests/`. GitHub Actions
runs the same command on every push and pull request
(`.github/workflows/check.yml`), and directly on pushes and pull requests to
`main` (`.github/workflows/ci.yml`).

`scripts/check_schema_pin.py` fails when the vendored schema no longer
matches the sha256 pinned in `schema/book-platform.contract.v1.schema.json.sha256`
(the canonical copy lives in `bookchaowalit-backend-core/contracts/`; change it
there first, then copy the schema and its pin here). Pass
`--canonical ../platform-backend-core` to also compare with a local checkout.

Run `uv sync --frozen --all-extras` and the PostgreSQL-backed runtime suite
for API verification. The Docker build installs from the same `uv.lock`.

## Contract surface

The service depends on Identity. Its interfaces, with
their auth, idempotency and error behaviour, are listed in
[`docs/CONTRACT-SURFACE.md`](docs/CONTRACT-SURFACE.md). Planned work is tracked
in [`docs/UPGRADE-PLAN.md`](docs/UPGRADE-PLAN.md).

## Migration gate

Before reactivation, validate the image, runtime grants, tenant isolation and
rollback using disposable state. Apply changes to the ownership contract,
platform registry and Ops CLI bootstrap together.

Every platform repository must copy
[`templates/ROLLBACK.md`](templates/ROLLBACK.md) to its own `docs/ROLLBACK.md`
and fill in the trigger, owner, steps, data impact and verification before it
enters migration stage 3. The template is not evidence that a rollback was
tested; the copy has a table where a drill can be recorded.

## Retained runtime

The Python 3.12+ and PostgreSQL 16+ runtime uses forced RLS and verified UUID
workspace JWTs. The operating guide records reactivation and rollback.
[API and operating guide](docs/runtime.md)
