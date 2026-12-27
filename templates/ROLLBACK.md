# Rollback: <platform repository>

Copy this file to `docs/ROLLBACK.md` in the platform repository and replace
every `<placeholder>`. Keep it consistent with `migration.rollback` in
`contract.json`. Never write credentials, connection strings or customer data
here; name the secret store path instead.

- Service: `<service>`
- Change covered: `<release, migration or route change>`
- Last known good version: `<image digest or commit SHA>`
- Last reviewed: `<YYYY-MM-DD>`

## Trigger

Start the rollback when any of these is true. Use measurable limits.

| Signal | Limit | Where it is observed |
| --- | --- | --- |
| Readiness check fails | `<for how many minutes>` | `<monitor or command>` |
| Error rate | `<percent over how many minutes>` | `<dashboard or query>` |
| Wrong or cross-workspace data | Any confirmed case | `<check or report>` |

## Owner

- Decides to roll back: `<role or name>`
- Runs the steps: `<role or name>`
- Backup if unavailable: `<role or name>`
- Informed before and after: `<consumers and channel>`

## Steps

Give the exact command or console action for each step.

1. Stop further releases and announce the rollback: `<action>`
2. Return consumers to the previous route or adapter: `<command>`
3. Restore the last known good version, or stop the service: `<command>`
4. Apply the data decision recorded below: `<command or "none">`
5. Run every check under Verification and record the results.

Expected duration: `<minutes, and whether measured in a drill or estimated>`

## Data impact

- Data owner and stores affected: `<platform, database and tables>`
- Writes made since the change: `<kept, replayed or lost, and how>`
- Schema: `<whether the previous version runs on the applied migrations>`
- Backup: `<location, age limit and restore command>`. Restore into a new
  database, never over the live one.
- Point of no return: `<the step after which rollback is unsafe, or "none">`

## Verification

The rollback is complete only when every check passes.

| Check | Command | Expected result |
| --- | --- | --- |
| Service or previous adapter is healthy | `<command>` | `<result>` |
| Consumers use the previous route | `<command>` | `<result>` |
| Workspace isolation holds | `<command>` | `<result>` |
| Data matches the impact stated above | `<command>` | `<result>` |

Drill and rollback record (`not run` until there is evidence):

| Date | Environment | Run by | Result | Evidence |
| --- | --- | --- | --- | --- |
| `<YYYY-MM-DD>` | `<disposable, staging or production>` | `<role or name>` | not run | `<link>` |
