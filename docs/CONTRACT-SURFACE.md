# Workspace feature-flag API

The retained `platform-developer` implementation owns versioned workspace
flags and their PostgreSQL rows. It uses Identity as its JWT issuer. The
Railway deployment and Gateway route were archived on 2026-11-18.
[Machine-readable contract](../contract.json) · [Application source](../src/platform_developer/app.py)

## Implemented interfaces

| ID | Interface | Auth |
| --- | --- | --- |
| `developer.http.health` | `GET /healthz` | Public |
| `developer.http.ready` | `GET /readyz` | Public |
| `developer.http.metrics` | `GET /metrics` | `metrics:read` |
| `developer.http.openapi` | `GET\|HEAD /openapi.json` | Public |
| `developer.http.flags-list` | `GET /v1/flags` | `flags:read` |
| `developer.http.flags-get` | `GET /v1/flags/{name}` | `flags:read` |
| `developer.http.flags-upsert` | `PUT /v1/flags/{name}` | `flags:write` |
| `developer.http.flags-delete` | `DELETE /v1/flags/{name}` with the current version query parameter | `flags:write` |
| `developer.http.flags-evaluate` | `POST /v1/flags/{name}/evaluate` | `flags:read` |

Readiness checks the applied migration, forced RLS and the runtime role's
effective database privileges. Flag mutations use optimistic versions.
Evaluation is deterministic across replicas for the same workspace, flag and
subject. [Runtime and reactivation guide](runtime.md)
