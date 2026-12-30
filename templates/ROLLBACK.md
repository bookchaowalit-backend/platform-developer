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

Outcome: `<restore route | remove route>`. Choose "remove route" when there is
no earlier version or adapter to return to, such as a failed reactivation.

When the trigger is wrong or cross-workspace data, disable the route (step 2)
first of all, before anything else is decided.

Before step 3 of "restore route", read "Data impact". Stop there, with the route off, and ask the
data owner when the previous version does not run on the applied migrations, or
the point of no return has passed: going back is then unsafe.

Give the exact command or console action for each step. For "remove route",
step 2 is required and also unregisters the route and puts affected consumers
back on their previous configuration, step 3 stops the service, and steps 5 to
7 are replaced by the "Route removed" checks. Preserve the database and applied
migrations.

Always fill in the command that disables the restored route, even when step 2
is not needed: step 7 uses it when a check fails.

- Disable the restored route: `<command>`

1. Stop further releases and announce the rollback: `<action>`
2. Disable the affected route, so no consumer reaches the service during the
   steps below: `<command>`. Stopping writes alone is not enough. "Not needed"
   is allowed only for "restore route" when the good version starts beside the
   live one and gets no traffic before step 6: `<why no traffic reaches it>`.
   Never leave the route on when the trigger is wrong or cross-workspace data,
   or when step 4 restores or replays data: writes accepted meanwhile would be
   lost. In that case also stop every other writer (jobs, queues, schedulers)
   and wait for requests already running to finish; for wrong or
   cross-workspace data, end those requests at once instead:
   `<command, and how you see that nothing writes any more>`
3. Restore the last known good version or previous adapter, with its own jobs
   and schedulers off until step 6: `<command>`
4. Apply the data decision recorded below: `<command or "none">`
5. Run the "Before consumers return" checks under Verification, including the
   check that the original trigger is gone. Do not continue until every one
   passes.
6. In every rollback, first stop the writers of the failed version and check
   that they are idle: `<command>`. Then start those of the restored version
   and return consumers to the restored route or adapter: `<command>`
7. Run the "After consumers return" checks and record all results. If one
   fails, run "Disable the restored route" above, stop the writers again and
   tell the owner.

Expected duration: `<minutes, and whether measured in a drill or estimated>`

## Data impact

- Data owner and stores affected: `<platform, database and tables>`
- Writes made since the change: `<kept, replayed or lost, and how>`
- Schema: `<whether the previous version runs on the applied migrations>`
- Backup: `<location, age limit and restore command>`. Restore into a new
  database, never over the live one.
- Point of no return: `<the step after which rollback is unsafe, or "none">`

## Verification

The rollback is complete only when every check for the chosen outcome passes:
the "Before" and "After consumers return" rows for "restore route", or the
"Route removed" rows for "remove route".

| When | Check | Command | Expected result |
| --- | --- | --- | --- |
| Before consumers return | Restored service or adapter is healthy | `<command>` | `<result>` |
| Before consumers return | Workspace isolation holds | `<command>` | `<result>` |
| Before consumers return | Data matches the impact stated above | `<command>` | `<result>` |
| Before consumers return | The original trigger does not happen on the restored version | `<command>` | `<result>` |
| After consumers return | Consumers use the restored route | `<command>` | `<result>` |
| After consumers return | Trigger signals are back within limits | `<command>` | `<result>` |
| Route removed | Route is no longer registered and no consumer reaches the service | `<command>` | `<result>` |
| Route removed | Database and applied migrations are preserved | `<command>` | `<result>` |
| Route removed | Data matches the impact stated above | `<command>` | `<result>` |

Drill and rollback record (`not run` until there is evidence):

| Date | Environment | Run by | Result | Evidence |
| --- | --- | --- | --- | --- |
| `<YYYY-MM-DD>` | `<disposable, staging or production>` | `<role or name>` | not run | `<link>` |
