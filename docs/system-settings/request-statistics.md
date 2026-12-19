---
sidebar_position: 3
title: Request Statistics
id: request-statistics
draft: false
description: How DreamFactory records request statistics for administrators and licence reports, what is and is not recorded, where it is kept, and how to read, export and verify it.
keywords: [DreamFactory request statistics, df:stats, system/statistics, licence report, attestation line, API request counts]
---

# Request Statistics

DreamFactory records request statistics for administrators and licence reports. Every installation (Linux, Docker,
Kubernetes and Windows, in every edition) counts the requests it serves, per service, method, status and caller type,
and keeps daily totals in its own system database. Administrators read them through the system API or the
`df:stats` command, and can export a licence report or print a one-line summary of a month.

Recording is part of DreamFactory 8.0 and later; its tables are created by the database migrations of the
upgrade. It needs no configuration, adds no background service and works without a scheduler.

## What is recorded

Per request:

- the service called (id, name and type) and the HTTP method;
- the response status, whether the response came from the cache, the response size and the duration;
- the caller type: an external client, a script calling the platform API, an MCP tool call, the AI features, the
  scheduler or a message subscription;
- for a request that was rejected before it reached a service, where it stopped (authentication, access check, rate
  limit, unknown route);
- the ids of the app, role and user that made the request, and of the DreamFactory agent when an agent made it
  (kept locally only);
- for MCP requests, the MCP method, the tool name and the number of tool calls.

Per node (each server, container or pod that serves requests):

- the hostname (kept locally only), PHP version, server API, operating system family and install type;
- CPU and memory limits and the clock offset from the database server.

Once a day, an inventory:

- the edition, whether the installation runs on a trial token, and a hash of the licence key;
- the DreamFactory version and installed DreamFactory package versions;
- installation facts: install type, whether it runs in Docker or Kubernetes, operating system family, PHP version
  and server API, system database driver and version, cache and queue drivers, and whether the scheduler runs;
- counts of services by type, of connections to databases and other systems (as keyed fingerprints of their host
  and database, never the names), of users and administrators, apps, roles, scripts and enabled features;
- the row counts and sizes of the request statistics tables.

For each closed day, the day's facts:

- the number of distinct services, tools, apps, roles, users, agents and connections with requests that day, the
  busiest hour's request count and the number of nodes seen;
- AI calls from the AI usage log by provider type and model: calls, input and output tokens, errors and, when the
  log records it, cost (model ids that are not public vendor model names are replaced by a keyed hash).

## What is not recorded

Request and response data, queries and filters, credentials, IP addresses, email addresses and user agents are never
recorded.

The local tables hold service, app and tool names and ids so that administrators can read their own statistics. The
licence report (export) replaces every name with a keyed hash and omits ids and hostnames.

## Where it is kept

| What | Where | Kept for |
|------|-------|----------|
| Buffer of recent requests (one small file per node and minute) | `storage/framework/stats` | until stored in the database, usually within minutes |
| Hourly rows | system database (`stat_hour`) | 35 days |
| Daily rows, daily inventory and the integrity chain | system database (`stat_day`, `stat_snapshot`, `stat_chain` and related `stat_*` tables) | 400 days (`DF_STATS_RETENTION_DAYS`) |
| Journal: a second copy of every closed day | `storage/framework/stats-journal` | 400 days |

Each request appends one line to the buffer after the response is sent (on php-fpm) or as a single short file write
(on other server APIs). The buffer is moved into the database in the background by later requests, by an
administrator's statistics read, by the scheduler where one runs, or by `php artisan df:stats flush`. A day is closed
48 hours after it ends (UTC), so late data from any node is included before the day's totals are fixed.

Closing a day needs the `name_salt` row that the migration stores in `stat_state`; it is never recreated, because a
new value would make the keyed names of later days unrelated to earlier ones. If the row is lost, no day closes until
it is restored from a database backup; `df:stats status`, `df:stats show` and the summary (`day_close`) say so, and the
open days remain readable.

:::warning
Do not point a file service at `storage/framework` or at the directories configured in `DF_STATS_PATH` and
`DF_STATS_JOURNAL_PATH`. The default `files` service uses `storage/app` and does not include them.
:::

## Reading the statistics

### System API

The `system/statistics` resource is read-only and available to system administrators only (role grants do not give
access). Each read first stores any buffered requests.

| Endpoint | Returns |
|----------|---------|
| `GET /api/v2/system/statistics` | today, the last seven days and the month to date for the main views, the integrity status, buffer storage health, whether days can be closed (`day_close`) and the previous month's attestation line |
| `GET /api/v2/system/statistics/daily?from=&to=&view=&group_by=` | daily rows for a period of up to 400 days, for one view, grouped by any of `service`, `channel`, `origin`, `status`, `cache_hit`, `app_class`, `verb`, `tool`, `agent` |
| `GET /api/v2/system/statistics/hourly?day=` | hourly totals for one day (last 35 days) |
| `GET /api/v2/system/statistics/snapshot?day=` | the daily inventory and the facts of a closed day |
| `GET /api/v2/system/statistics/report?month=YYYY-MM` | the licence report for a month (the same document as `df:stats export`) |
| `GET /api/v2/system/statistics/integrity` | verification result, journal status, report submission state and attestation lines |
| `GET /api/v2/system/statistics/nodes` | the nodes that recorded requests, with their hostnames |

The views are:

| View | Counts |
|------|--------|
| `requests` | requests from outside DreamFactory that reached a data, file, remote or GraphQL service and were not answered with 401, 403 or 429; requests of the admin interface are left out |
| `requests_incl_admin_ui` | the same, including the admin interface |
| `calls` | the same requests whatever their status, plus MCP tool calls (each tool call once); System API MCP tool calls and AI gateway calls are listed on their own lines |
| `requests_uncached`, `calls_uncached` | the two views above without responses served from the cache |
| `failed` | requests that failed or were rejected, by where they stopped |
| `internal` | calls DreamFactory made to itself while answering a request (scripts, MCP tools), counted once at the entry and listed here separately |
| `scripts` | script runs, by engine |
| `console` | work started by the scheduler or a message subscription |
| `unique_apis` | distinct services with requests |
| `agents` | requests and calls made by DreamFactory agents |

### Command line

Run the commands as the web server user (for example `sudo -u www-data php artisan df:stats status`). A command run
as root on an installation whose `storage` directory belongs to another user creates no files there and logs to the
console.

| Command | What it does |
|---------|--------------|
| `php artisan df:stats` or `df:stats status` | whether recording is on, the buffer per node, whether the buffer directory is writable, the last rollup, whether days can be closed and the journal status |
| `df:stats show [--from= --to= --view= --by= --json]` | the summary, or daily rows of a view grouped by the given dimensions |
| `df:stats flush [--all]` | store this node's buffered requests now; `--all` also takes the file being written and every node directory |
| `df:stats rollup [--force]` | store, roll up and close days now |
| `df:stats export [--month=YYYY-MM \| --from= --to=] [--out=file]` | write the licence report |
| `df:stats attest [--month=YYYY-MM] [--partial]` | print the attestation line of a month |
| `df:stats verify [--from= --to=] [--file=export.json]` | check the stored days, or an exported report, against the integrity chain; exit code 1 on a mismatch |
| `df:stats rebuild --from-journal [--dry-run]` | restore missing or damaged days from the journal; days that still verify are never changed |
| `df:stats ack --file= \| --line=` | import an acknowledgement of a report from DreamFactory (installations without outbound access) |
| `df:stats install` | create the request statistics tables that are missing (see [When something fails](#when-something-fails)) |
| `df:stats repair` | the same, and add unique keys that are missing on existing tables |
| `df:stats purge --confirm` | remove the request statistics tables and the files request statistics wrote; other files in the configured directories are left alone |

With `DF_STATS_ENABLED=false` every command except `status` prints that request statistics are turned off and does
nothing.

`flush` and `rollup` run straight away even while the node is paused (see below), and a run that succeeds ends the
pause. `rollup --scheduled`, used by the scheduler and the Windows task, respects the pause, works in short
budgets, ends itself after four minutes (on Windows the task's own ten-minute limit applies) and always exits with
code 0.

## When something fails

Request statistics never change how DreamFactory answers a request, and a failure in them never stops a request,
a job, a migration or an install:

- **Recording** appends to the buffer without waiting: if a buffer file is busy the next one is used, and if the
  buffer cannot be written the request is counted as dropped. Requests are never answered more slowly because of it.
- **Database work** (storing, rolling up, administrator reads) uses its own connection with short limits: 3 seconds
  to connect, and lock and statement timeouts of 5 seconds on web requests and 30 seconds in commands. A lost
  connection is not reopened within the same run. Only one run at a time works on a node's buffer.
- **Pauses**: when the database cannot be reached, the tables are missing or a rollup fails, the node pauses that
  work for 60 seconds, doubling after each further failure up to one hour. Recording goes on meanwhile (up to
  `DF_STATS_SEGMENT_CAP_MB`), and the first run that succeeds ends the pause. `df:stats status` shows `paused (db)` or
  `paused (rollup)` with the reason and the time it ends; the summary of `GET system/statistics` has the same under
  `health.paused`.
- **Logging**: each kind of failure is logged at most once an hour per node.
- **Tables**: the migration never fails because of these tables. If they could not be created (for example the
  database user may not create tables), `df:stats status` says `tables missing`, `system/statistics` answers 503, and
  `php artisan df:stats install` creates them once the cause is fixed.
- **Day closing** reads everything it needs before it writes, and writes only the statistics tables.

To turn everything off, set `DF_STATS_ENABLED=false` (see [Settings](#settings)).

## Licence reports and the attestation line

`df:stats export` (or `GET system/statistics/report`) produces a JSON document with, per closed day, the daily rows
(names replaced by keyed hashes), the inventory, the day's facts and a data quality block, plus the totals of the
period and the integrity chain. It contains no request data, names, ids, hostnames or addresses. A JSON Schema for the
document ships with DreamFactory (`vendor/dreamfactory/df-core/resources/stats/payload-v1.schema.json`).

`df:stats attest` prints one line that summarises a month:

```
DF-STAT v1 <environment id> <YYYY-MM> rv=<views version> days=<closed>/<in month> requests=<n> calls=<n> head=<chain head> chk=<check>
```

The line can be copied into an email or a support ticket. `chk` catches transcription errors. A month with days that
are not closed yet is only attested with `--partial`.

The software can also submit the licence report to DreamFactory. In this release this is disabled and no destination
is configured: `DF_STATS_CHECKIN` is `false`, `DF_STATS_CHECKIN_URL` is empty and no report keys are configured, so
nothing is sent. `df:stats status` shows `report submission: disabled`.

## Integrity and its limits

When a day is closed, its rows are written in a fixed canonical form, a digest of that form is stored and linked to
the previous day's digest (a hash chain), and the day is appended to the journal. `df:stats verify` recomputes the
digests and compares the chain with the journal. This detects accidental loss or edits of stored days, a damaged
journal, gaps in recording (days with no data or nodes that stopped recording) and other data quality issues, which
are listed in each day's quality block.

The limits are deliberate and worth knowing:

- The keys used for the chain are derived from the installation's own `APP_KEY` and database. Whoever administers
  the installation holds them and could rebuild the whole chain, so the chain shows consistency, not who made a
  change. Only a chain head that has left the installation (for example in an attestation line sent with a licence
  report) fixes the history up to that day.
- Encrypting the tables locally would not change this, so DreamFactory does not do it.
- `DF_STATS_ENVIRONMENT` is a declaration by the administrator.
- After an `APP_KEY` change, `verify` reports from which day the new key is in use.
- On Kubernetes without a storage volume, the journal lives in the pod and is recreated with it; the database copy
  remains.

## Settings

All settings are optional; the defaults need no change. Set them in `.env` (Docker images copy them from the
container environment; see the df-docker and df-helm READMEs).

| Setting | Default | Meaning |
|---------|---------|---------|
| `DF_STATS_ENABLED` | `true` | Record request statistics. Any value other than `true`, `1`, `yes` or `on` turns them off: nothing is recorded, nothing is written to the database and `df:stats` commands other than `status` do nothing. Turn off only for troubleshooting; the gap shows as days without data. |
| `DF_STATS_ENVIRONMENT` | `unspecified` | Declared environment: `production`, `non-production` or `unspecified`. |
| `DF_STATS_PATH` | `storage/framework/stats` | Buffer directory. Relative values resolve against the install root. |
| `DF_STATS_JOURNAL` | `true` | Keep the journal. |
| `DF_STATS_JOURNAL_PATH` | `storage/framework/stats-journal` | Journal directory. Keep it outside every file service root. |
| `DF_STATS_INLINE_FLUSH` | `auto` | When buffered requests are stored from web requests: `auto`, `always` or `never`. With `never` they are stored only by the scheduler, the request to the server itself (see Platform notes), administrator reads and `df:stats` commands. |
| `DF_STATS_INTERNAL_BASE_URL` | empty | Origin DreamFactory uses to call itself, for example `http://127.0.0.1`. The installers and the Docker image set it. The request to the server itself (see Platform notes) is only sent to an IP address. |
| `DF_STATS_SEGMENT_CAP_MB` | `64` | Per-node limit of buffered, not yet stored requests, in MB. |
| `DF_STATS_RETENTION_DAYS` | `400` | Days the daily records are kept (minimum 400). |
| `DF_STATS_CHECKIN` | `false` | Submit the licence report. Disabled; no destination is configured in this release. |
| `DF_STATS_CHECKIN_URL` | empty | Destination of the licence report. Empty means nothing is ever sent. |
| `DF_STATS_PROXY` | empty | Outbound proxy for the licence report. |

After changing a setting on an installation that caches its configuration (`php artisan config:cache`), run
`php artisan config:cache` (or `config:clear`) again, and restart queue workers and message subscribers: they keep
the settings they started with until they restart.

## Platform notes

- **Linux (php-fpm)**: all work happens after the response is sent. With the Apache module (`mod_php`) the request
  only appends to the buffer; storing it is started separately through a short request to the server itself.
- **Windows (IIS)**: the installer registers the scheduled task `DreamFactory request statistics`, which runs
  `php artisan df:stats rollup --scheduled` every 15 minutes, and, when Microsoft Defender is present, excludes
  `storage\framework\stats` from its scans.
- **Docker**: keep `storage/` on a volume (the shipped compose files do). Containers that share a volume each use
  their own buffer directory; the buffer of a re-created container is picked up by the next one.
- **Kubernetes (Helm)**: a `preStop` hook stores a pod's buffer before the pod stops. Enable the chart's optional
  storage volume to keep `storage/` across pod restarts.
- **Several nodes on one system database**: each node buffers on its own; one node at a time rolls up, chosen through
  a lease row in the database.
- **Cached routes**: installations that run `php artisan route:cache` need `route:cache` (or `route:clear`) again
  after the upgrade, so the internal route used by the request to the server itself exists. Until then, buffered
  requests are stored by the scheduler, administrator reads and `df:stats` commands.
