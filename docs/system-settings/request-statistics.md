---
sidebar_position: 3
title: Request Statistics
id: request-statistics
draft: false
description: How DreamFactory records request statistics for administrators and licence reports, what is and is not recorded, where it is kept, the daily licence report sent to DreamFactory, and how to read, export and verify it.
keywords: [DreamFactory request statistics, df:stats, system/statistics, licence report, attestation line, API request counts]
---

# Request Statistics

DreamFactory records request statistics for administrators and licence reports. Every installation (Linux, Docker,
Kubernetes and Windows, in every edition) counts the requests it serves, per service, method, status and caller type,
and keeps daily totals in its own system database. Once a day it sends a licence report to DreamFactory (see
[The daily licence report](#the-daily-licence-report)). Administrators read the statistics through the system API or
the `df:stats` command, and can export the licence report or print a one-line summary of a month.

Recording and the daily licence report are part of DreamFactory 8.0 and later and are always on; the tables are
created by the database migrations of the upgrade. They need no configuration, add no background service and work
without a scheduler.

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
- for MCP requests, the MCP method, the tool name and the number of tool calls;
- for requests from outside DreamFactory, three classes computed on this instance when the request is recorded (see
  [Request classes](#request-classes)): the kind of client from its `User-Agent` header, the kind of host name the
  client used, and the kind of client address. The header values, host names and addresses are not stored.

Per node (each server, container or pod that serves requests):

- the hostname (kept locally only), PHP version, server API, operating system family and install type;
- CPU and memory limits (the CPU quota only when the container or pod has one) and the clock offset from the
  database server;
- the declared environment and the classes of the node's settings, refreshed at most hourly (see
  [Environments, nodes and copies](#environments-nodes-and-copies)).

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
  busiest hour's request count, the requests per UTC hour (`hours`) and the number of nodes seen;
- AI calls from the AI usage log by provider type and model: calls, input and output tokens, errors and, when the
  log records it, cost (model ids that are not public vendor model names are replaced by a keyed hash);
- the environment facts of the day's nodes, requests per node, the request class counts, node-hours and CPU hours,
  and the classes of the connections used (see [Day facts](#day-facts)).

## What is not recorded

Request and response data, queries and filters, credentials and email addresses are never recorded. User agents, the
host names clients use, client IP addresses and `X-Forwarded-For` values are read only to classify the request (see
[Request classes](#request-classes)); the values themselves are never stored.

The local tables hold service, app and tool names and ids so that administrators can read their own statistics. The
licence report (export) replaces every name with a keyed hash and omits ids and hostnames.

## Where it is kept

| What | Where | Kept for |
|------|-------|----------|
| Buffer of recent requests (one small file per node and minute) | `storage/framework/stats` | until stored in the database, usually within minutes |
| The same while that directory is busy, slow or does not answer | the server's memory (`/dev/shm`, or the temp directory where there is none) | until moved to `storage/framework/stats` or stored in the database, usually within a minute or two |
| Hourly rows | system database (`stat_hour`) | 35 days |
| Daily rows, daily inventory and the integrity chain | system database (`stat_day`, `stat_snapshot`, `stat_chain` and related `stat_*` tables) | 400 days (`DF_STATS_RETENTION_DAYS`) |
| Journal: a second copy of every closed day | `storage/framework/stats-journal` | 400 days |
| Copy of each licence report sent to DreamFactory | `storage/framework/stats-sent` | 400 days |

Each request appends one line to the buffer after the response is sent (on php-fpm) or as a single short file write
(on other server APIs). The buffer is moved into the database in the background by later requests, by an
administrator's statistics read, by the scheduler where one runs, or by `php artisan df:stats flush`. A day is closed
48 hours after it ends (UTC), so late data from any node is included before the day's totals are fixed.

The installation's identity (`env_id`, `name_salt` and `first_day` in `stat_state`) is created by the first rollup,
not by the migration, so a system database migrated while an image was built gets its own identity on each
installation started from it. Until then `df:stats status` shows `identity: not created yet` and days wait to be
closed.

Closing a day needs the `name_salt` row; once a day has been closed it is never recreated, because a new value would
make the keyed names of later days unrelated to earlier ones. If the row is lost, no day closes until it is restored
from a database backup; `df:stats status`, `df:stats show` and the summary (`day_close`) say so, and the open days
remain readable.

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
| `GET /api/v2/system/statistics` | today, the last seven days and the month to date for the main views, the integrity status, buffer storage health, whether days can be closed (`day_close`), the previous month's attestation line and the declared environment of each node seen in the last 24 hours with its notes (`environments`) |
| `GET /api/v2/system/statistics/daily?from=&to=&view=&group_by=` | daily rows for a period of up to 400 days, for one view, grouped by any of `service`, `channel`, `origin`, `status`, `cache_hit`, `app_class`, `verb`, `tool`, `agent` |
| `GET /api/v2/system/statistics/hourly?day=` | hourly totals for one day (last 35 days) |
| `GET /api/v2/system/statistics/snapshot?day=` | the daily inventory and the facts of a closed day |
| `GET /api/v2/system/statistics/report?month=YYYY-MM` | the licence report for a month (the same document as `df:stats export`) |
| `GET /api/v2/system/statistics/integrity` | verification result, journal status, the state of the daily licence report (`checkin`: destination, last day sent, last failure and next attempt) and attestation lines |
| `GET /api/v2/system/statistics/nodes` | the nodes that recorded requests, with their hostnames and environment facts (`env`) |

The views are:

| View | Counts |
|------|--------|
| `requests` | REST, GraphQL and file requests from outside DreamFactory that reached a service other than a system service (databases, files, remote, scripted and AI services, among others) and were not answered with 401, 403 or 429. Left out: system, user, API docs, email, log, cache, limit, event, authentication and MCP services, requests rejected before they reach a service, and requests of administrators in the admin interface |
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
| `php artisan df:stats` or `df:stats status` | this node's declared environment, the buffer in memory and per node, whether requests go to the storage or to memory at the moment and why, any pause (see [When something fails](#when-something-fails)), the last rollup, the installation identity, the declared environment of the nodes seen in the last 24 hours with notes, whether days can be closed, the journal status and the daily licence report (last day sent, last failed attempt and the next one) |
| `df:stats show [--from= --to= --view= --by= --json]` | the summary, or daily rows of a view grouped by the given dimensions |
| `df:stats flush [--all]` | store this node's buffered requests now; `--all` also takes the file being written and every node directory |
| `df:stats rollup [--force]` | store, roll up and close days now |
| `df:stats export [--month=YYYY-MM \| --from= --to=] [--sealed] [--out=file]` | write the licence report (by default of the previous month); `--sealed` writes it encrypted to DreamFactory's public key, so that only DreamFactory can open it: this is the file to send from an installation without internet access |
| `df:stats checkin [--dry-run]` | send the closed days not yet sent to DreamFactory now; `--dry-run` shows the report that would be sent, in plain form, and the destination, without sending |
| `df:stats attest [--month=YYYY-MM] [--partial]` | print the attestation line of a month |
| `df:stats verify [--from= --to=] [--file=export.json]` | check the stored days, or an exported report, against the integrity chain; exit code 1 on a mismatch |
| `df:stats rebuild --from-journal [--dry-run]` | restore missing or damaged days from the journal; days that still verify are never changed |
| `df:stats ack --file= \| --line=` | import an acknowledgement of a report from DreamFactory (installations without outbound access) |
| `df:stats install` | create the request statistics tables that are missing and add columns that newer versions added (see [When something fails](#when-something-fails)) |
| `df:stats repair` | the same, and add unique keys that are missing on existing tables |
| `df:stats new-env` | give this installation its own identity, for a copy of a system database that is now a separate installation (see [Copies of the system database](#copies-of-the-system-database)) |
| `df:stats rekey` | replace the installation's signing key; the previous key signs a statement for the new one (see [Licence reports and the attestation line](#licence-reports-and-the-attestation-line)) |

`flush` and `rollup` run straight away even while the node is paused (see below), and a run that succeeds ends the
pause. `rollup --scheduled`, used by the scheduler and the Windows task, respects the pause, works in short
budgets, ends itself after four minutes (on Windows the task's own ten-minute limit applies) and always exits with
code 0.

## When something fails

Request statistics never change how DreamFactory answers a request, and a failure in them never stops a request,
a job, a migration or an install:

- **Recording** never pauses, and a request never waits for another one. One request at a time writes to the
  storage; the others write to the server's memory at that moment. When a write to the storage fails, takes a quarter
  of a second or does not come back for two seconds, the node records every request in memory instead and stores them
  in the database from there. A request tries the storage again every two seconds (every 30 seconds where the client
  waits for that write, as with the Apache module), and recording returns to it as soon as it is fast again.
  `df:stats status` shows since when and why (`recording: the storage is slow since ...`). No request is missing
  because of it. A storage that does not answer at all keeps the one process that was writing to it (two when the
  memory is full as well) until it answers again; where the client waits for that write, that client waits too.
- **Limits**: the buffer in memory takes at most 16 MB and a quarter of `/dev/shm`, the one on the storage 64 MB
  (`DF_STATS_SEGMENT_CAP_MB` raises it). Long before a limit is reached, for example while the system database is away
  for days, buffered requests are combined into one line per kind of request with their number, so the number of
  requests stays exact. Buffered requests do not expire. If the storage, the memory and the temp directory cannot take
  a request at all, its time and number are kept in a counter and reported as a gap.
- **Database work** (storing, rolling up, administrator reads) uses its own connection with short limits: 3 seconds
  to connect, 2 seconds to wait for a lock, and statement timeouts of 5 seconds on web requests (20 seconds for the
  queries of an administrator read) and 30 seconds in `df:stats` commands. Work started from a web request (after a
  response, by the request to the server itself, or to bring the numbers up to date before an administrator read)
  starts no statement after its time limit of about 3 seconds and continues with a later run. The requests that
  queued jobs, scheduled tasks and other console commands make are stored at the end of each job or command (and
  after 500 requests or a minute in a long one) with 5-second statements and the same 3-second limit; what cannot be
  stored then is kept in the node's buffer and stored later. A lost connection is not reopened within the same run. Only one run at a time
  works on a node's buffer.
- **Pauses**: when the database cannot be reached or is too slow for such a run, the tables are missing or a rollup
  fails, the node pauses that work for 60 seconds, doubling after each further failure up to one hour. A day that
  cannot be closed for another reason pauses only the closing of days; storing, the journal and the licence report of
  days already closed go on. Recording goes on meanwhile, and the first run that succeeds ends the pause.
  `df:stats status` shows `paused (db)`, `paused (rollup)`, `paused (close)` or `paused (send)` with the reason and
  the time it ends; the summary of `GET system/statistics` has the same under `health.paused`.
- **Pauses in the report**: every pause is noted when it starts, and the next day that closes lists the pauses of
  that day (and of earlier days noted after those closed) in its quality block as `paused`: the day, the part
  (`db`, `rollup`, `close` or `send`), the reason, the seconds paused, the number of pauses and of nodes.
  The seconds are the length each pause was set to when it started, within that day; a pause that a successful run
  ends early still counts in full.
- **Recording in the report**: when there is something to say about it, the quality block of a day has `recording`:
  - `backup`: requests that were recorded in memory or the temp directory while the storage was in trouble (`n`), for
    how many seconds (`s`) and when, with the reason (`slow`, `failed`, `hung`). They are counted like all others.
  - `reduced`: requests that were counted with fewer details, for example without the user.
  - `gaps`: requests that could not be recorded: the first and last time, their number (`n`, or `null` when it is not
    known) and that of other entries, and the reason (`no_place`: nothing could take them; `backlog`: the buffer was
    full for so long that its oldest part was given up; `unreadable`: a damaged file). They are in no other figure of
    the day. Only a day with a gap has `enabled_all_day` `0`, and `paused` then lists the part `record`.
  - `restarts`: nodes that ended without a clean stop, for example a container that was killed, and the seconds
    between what they had stored last and their end.
- **Stopping**: a container of the official image and a pod of the Helm chart store what is in memory when they are
  stopped. Elsewhere it stays in memory across a restart of php-fpm or the web server; before a server is shut down
  for good, run `php artisan df:stats flush --all`.
- **While the storage does not answer**, days still close; the journal and the licence report, which are kept as
  files, wait until it does.
- **Licence report**: see [The daily licence report](#the-daily-licence-report). A blocked or slow network never
  slows a request.
- **Logging**: each kind of failure is logged at most once an hour per node.
- **Tables**: the migrations never fail because of these tables. If they could not be created (for example the
  database user may not create tables), `df:stats status` says `tables missing`, `system/statistics` answers 503, and
  `php artisan df:stats install` creates them once the cause is fixed. A column that a newer version adds (such as
  `stat_node.env`) is only ever added by a migration or by `df:stats install` or `repair`, never while serving
  requests; without it the statistics work and only the node's environment facts are not kept.
- **Environment facts** are refreshed after a node's buffer has been stored, as a separate update; if it fails, only
  the facts are missing, and the node does not pause.
- **Day closing** reads everything it needs before it writes, and writes only the statistics tables.

## Environments, nodes and copies

An installation is one system database: every node that writes to it belongs to it, whether the nodes sit behind a
load balancer, scale automatically or are replaced in a blue/green deployment. Each node records its own requests
once, so neither load balancing nor scaling counts a request twice.

### Declaring the environment

Set `DF_STATS_ENVIRONMENT` in `.env` on every node (the Docker image and the Helm chart copy it from the container
environment). The value is read by the web server, so a value set only in the shell of a console command does not
count. Accepted values, without regard to case, spaces, dashes and underscores:

| Declared as | Recorded as |
|-------------|-------------|
| `production`, `prod`, `prd`, `live` | `production` |
| `dr`, `standby` | `production` (the alias records that the node is a standby) |
| `non-production`, `nonprod`, `dev`, `development`, `test`, `testing`, `qa`, `uat`, `sit`, `staging`, `stage`, `stg`, `preprod`, `sandbox`, `demo`, `training`, `trial`, `perf`, `lab`, `poc` | `non-production` |
| empty or `unspecified` | `unspecified` |
| anything else | `unspecified`, and `df:stats status` notes that the value is not recognised |

The value is recorded as the canonical value plus the alias it was given as (from the list above, or `other`); the
text itself is not stored. `df:stats status` and the summary (`environments`) show each node's declaration and note
when nodes declare both production and non-production, when some nodes declare a value and others do not, and when a
value is not recognised.

### Node environment facts

Each node keeps a small set of facts about the environment it runs in (`stat_node.env`). Every value is classified on
this instance into a short class; host names, the URL, the namespace and database names are never stored. Where a
value has to be comparable between copies of the same installation, it is kept as a keyed hash (16 hexadecimal
characters of an HMAC with the installation's name key). The facts are refreshed at most once an hour by the web
server after it has stored its buffer; a console command fills them only for a node that has none yet.

| Field | Values | Read from |
|-------|--------|-----------|
| `declared`, `alias` | `production`, `non-production`, `unspecified`; the alias (see above) | `DF_STATS_ENVIRONMENT` |
| `app_env` | `production`, `non-production`, `default` (`local`, the shipped value), `other`, `unset` | `APP_ENV` |
| `debug` | `0` or `1` | `APP_DEBUG` |
| `url`, `url_h` | `default` (unset or localhost), `address`, `internal`, `nonprod`, `prod`, `named`; keyed hash of the host | the host of `APP_URL` |
| `host` | `opaque` (a container id), `nonprod`, `prod`, `named` | the node's hostname |
| `ns`, `ns_h` | `none` (not on Kubernetes), `nonprod`, `prod`, `named`; keyed hash | the Kubernetes namespace file (see Platform notes) |
| `db_name`, `db_host` | `nonprod`, `prod`, `named`; `loopback`, `address`, `internal`, `nonprod`, `prod`, `named` | the system database name and host |
| `platform` | `kubernetes`, `docker`, `windows` or the operating system family | the container runtime files |
| `site`, `site_prev`, `site_at` | keyed id of the system database the node writes to; the previous one and when it changed | one catalog query, see below |

Names are classified by whole words (split at `.`, `-`, `_`, `/` and `:`, with an optional number at the end):
`dev`, `devel`, `develop`, `development`, `test`, `testing`, `tst`, `qa`, `uat`, `sit`, `stage`, `staging`, `stg`,
`sandbox`, `sbx`, `demo`, `poc`, `preprod`, `nonprod`, `preview`, `perf`, `loadtest`, `playground` and `scratch`
(and `pre` or `non` followed by `prod`) give `nonprod`; `prod`, `production`, `prd` and `live` give `prod`; both or
neither give `named`. So `dev2` and `qa01` match, while `latest`, `developer` and `contest` do not. In DNS names only
the labels left of the registered domain are looked at (`api.acme-training.co.uk` is `named`, `dev.acme.com` is
`nonprod`). Addresses, single-label names and names under `.local`, `.internal`, `.lan`, `.home.arpa` and `.svc` are
`internal`; names under `.test`, `.localhost`, `.example` and `.invalid` are `nonprod`.

The site id identifies the database the installation currently runs on. Each node computes it at most hourly with one
catalog query on the statistics connection:

| System database | Read |
|-----------------|------|
| MySQL | `@@server_uuid` and `DATABASE()` |
| MariaDB | `DATABASE()` only |
| PostgreSQL | `pg_control_system().system_identifier` (when the database user may read it), `current_database()` and the database's oid |
| SQL Server | `database_guid` of `sys.database_recovery_status` for `DB_ID()` (when readable) and `DB_NAME()` |
| SQLite | the file's real path and inode (on Windows its creation time) |

The values go into an HMAC with the name key; only the first 16 hexadecimal characters are kept. When the query
fails the node keeps its last known site, so an unreadable catalog never looks like a change.

### Copies of the system database

A copy of the system database (a backup restored into another environment, a cloned virtual machine) carries the
installation's identity and history. Its nodes write to another site, so the day facts record that the site changed,
whether the same nodes wrote to the old and the new site, and the time between the last write under the old site and
the first under the new one. When a recent closed day shows a new site, none of the nodes carried over and more than
an hour passed in between, `df:stats status` and the summary note that the system database was restored, moved or
copied:

- if this is a separate installation (for example a test copy of production), run `php artisan df:stats new-env` on
  it once. It gives the copy its own identity and install key; days not yet closed are counted under the new
  identity. On a database where no day has been closed yet (for example one that came with an image), it also
  replaces the name key, so the copy's keyed values are unrelated to those of any other installation;
- for a restore or move of this installation, or a failover of its database, nothing is needed.

A failover under running nodes keeps the same nodes and is not noted; replacing every node during a short
maintenance window is not noted either.

### Keyed values and their limit

Keyed hashes and ids (`url_h`, `ns_h`, `site`, node ids in the day facts, connection fingerprints) use a key derived
from the `name_salt` row of the installation's own database, which never leaves it. Copies of one installation share
the key, so their values can be compared with each other and with nothing else. Whoever holds the system database (the
administrator, a backup, an image that contains one) also holds the key and could test guesses against these values;
DreamFactory support never asks for the `stat_state` table.

### Request classes

Requests from outside DreamFactory carry three classes, computed when the request is recorded from header and server
values that are cut to a fixed length:

| Class | Values | From |
|-------|--------|------|
| agent | 1 none; 2 load balancer or platform health check (AWS ELB and Route 53, Google Cloud, Azure, Cloudflare, Envoy); 3 orchestrator probe (`kube-probe`, Consul); 4 uptime monitor (Datadog Synthetics, UptimeRobot, Pingdom, StatusCake, Site24x7, Blackbox exporter, New Relic, Zabbix, Uptime Kuma, Checkly and others); 5 browser; 6 API or load-test tool (Postman, Insomnia, HTTPie, Bruno, k6, JMeter and others); 7 other | `User-Agent` |
| host | 1 address or internal name; 2 non-production name; 3 other name | `Host`, and `X-Forwarded-Host` only when `Host` is an address or internal name (as behind a proxy) |
| client | 1 loopback; 2 private or reserved; 3 public | the connection's address, or the left-most `X-Forwarded-For` entry when it is a public address |

Hourly and daily rows keep only the agent classes 2 to 4, in bits 8 to 10 of `flags` (so health checks, probes and
monitors that reach an API path are always visible next to the totals). The other classes exist only in the daily
counts of the day facts (`traffic`), so they never multiply the rows of a day.

### Day facts

Besides the counts listed under [What is recorded](#what-is-recorded), each closed day records:

| Fact | Content |
|------|---------|
| `environment` | the declaration that covers most of the day's requests, or `mixed` when production and non-production each cover more than a tenth (nodes without facts count as unspecified) |
| `env` | per declared value the nodes and requests; the aliases used; whether declarations differ (`mixed`) or only some nodes declare one (`partial`); node counts per class of each node fact; up to four `url_h` and `ns_h` values; up to four sites with their node counts, `site_switch`, `site_continuity` and `site_gap_s` |
| `nodes` | requests per node, by keyed node id (12 hexadecimal characters; the 200 nodes with the most requests, the rest as `other`) |
| `traffic` | requests from outside DreamFactory per agent, host and client class, with and without an app key and an admin session (keys such as `a5h3c3k1m0`), and per UTC hour those from browsers and other clients without an admin session |
| `capacity` | node-hours with at least one recorded request (`active_node_hours`; idle nodes are not seen), CPU hours of the nodes that have a CPU quota, and the node-hours of nodes without one by their CPU count (a pod without a CPU limit sees every core of its host, so these are never turned into CPU hours) |
| `hours` | entries per UTC hour, calls inside DreamFactory included |
| `request_hours` | requests from outside DreamFactory per UTC hour, as in the `requests` view |
| `open_days` | requests, calls and entries so far of the later days that are not closed yet |
| `connectors.env` | the day's connections by class: `sample` (a sample database such as sakila, world, northwind, AdventureWorks, dellstore, pagila, chinook, classicmodels, employees or sportsdb), `nonprod` (a non-production host or database name), `loopback`, `other`, `unknown` |

The inventory (`snapshot`) records the environment of the nodes seen in the last 24 hours, combined in the same way,
and each node's classes.

## Licence reports and the attestation line

`df:stats export` (or `GET system/statistics/report`) produces a JSON document with, per closed day, the daily rows
(names replaced by keyed hashes), the inventory, the day's facts and a data quality block, plus the totals of the
period and the integrity chain. It contains no request data, names, ids, hostnames or addresses. Only days within
the retention period (`DF_STATS_RETENTION_DAYS`) are included; older days are no longer stored. A JSON Schema for the
document ships with DreamFactory (`vendor/dreamfactory/df-core/resources/stats/payload-v1.schema.json`).

`df:stats attest` prints one line that summarises a month:

```
DF-STAT v2 <environment id> <YYYY-MM> rv=<views version> days=<closed>/<in month> requests=<n> calls=<n> env=<p|n|u|m> site=<site|-> head=<chain head> chk=<check>
```

`env` is the declared environment that covers most of the month's requests: `p` production, `n` non-production, `u`
unspecified, or `m` when production and non-production each cover more than a tenth of them. `site` is the first six
characters of the keyed id of the system database the nodes wrote to most (see
[Copies of the system database](#copies-of-the-system-database)), or `-` when it is not known.

The line can be copied into an email or a support ticket. `chk` catches transcription errors. A month with days that
are not closed yet is only attested with `--partial`. Lines of the earlier format (`DF-STAT v1`, without `env` and
`site`) still verify.

DreamFactory's public keys ship with the software: a report written with `df:stats export --sealed` can only be
opened by DreamFactory, so it can be sent by any means, and `df:stats ack` checks that an acknowledgement was signed
by DreamFactory before importing it.

Each report is signed with the installation's own key, which is created with the identity and kept in the system
database. After `df:stats rekey` or `df:stats new-env`, the previous key signs a statement for the new key
(`install_pk_change`: both keys, the environment id, the last acknowledged head or else the head of the last closed
day, and the time), and reports carry it until DreamFactory has acknowledged one of them. `df:stats verify --file`
checks it. When the previous key is no longer available, for example after a system database was restored without its
statistics state, reports carry no statement, and DreamFactory asks the administrator to confirm the key change
before it counts the days reported under the new key.

## The daily licence report

Once a day every installation sends DreamFactory a licence report: the closed days it has not sent yet, in the form
`df:stats export` writes (see above), sealed to DreamFactory's public key so that only DreamFactory can open it. It
contains counts (requests and calls per day, broken down by keyed service and tool hashes, method, status and caller
type), keyed hashes instead of names, the facts of each day and of the environment (DreamFactory version, edition,
platform, declared environment and the node facts described above), each day's quality block and the integrity
chain. It contains no request data, names, ids, hostnames or addresses.

- **Destination**: `https://updates.dreamfactory.com/stat-report/v1`. It is part of the software and cannot be
  changed. DreamFactory answers with an acknowledgement signed with its key; the installation checks it and records
  the last day acknowledged.
- **Always on**: no setting turns the report off. A copy of each report sent is kept in
  `storage/framework/stats-sent` for the retention period.
- **When**: the scheduled task (`df:stats rollup --scheduled`) sends it where a scheduler runs; otherwise a rollup
  started after a response (php-fpm) or through the request to the server itself does. A report is never sent while a
  client waits for a response, including an administrator's statistics read.
- **Time limits and retries**: an attempt from the scheduled task waits at most 20 seconds (5 to connect); one
  started by a web request gets only what is left of its 3-second budget. After a failure the next attempt comes an
  hour later, then two, four and so on, up to a day apart. Each failed attempt logs one line with a short reason
  (such as `dns`, `connect`, `timeout`, `tls`, `proxy` or `http_503`); `df:stats status` and
  `GET system/statistics/integrity` show it with the time of the next attempt. Recording and everything else go on.
- **Networks**: where outbound HTTPS needs a proxy, set `DF_STATS_PROXY`. Without it, `HTTPS_PROXY` (or
  `ALL_PROXY`) and `NO_PROXY` apply when the PHP process sees them (php-fpm passes only the variables of its pool
  configuration, and `.env` values are read only while the configuration is not cached). Certificates are checked
  (on Windows, unless `curl.cainfo` names a CA file, against the Windows certificate store), redirects are not
  followed, and an answer that is not the receiver's (for example a sign-in page of a network that intercepts
  requests) counts as a failure.
- **Without internet access**: everything stays in the system database and the reports are not lost. Write last
  month's report with `php artisan df:stats export --sealed --out=<file>` (add `--month=YYYY-MM`, or `--from=` and
  `--to=`, for another period) and send the file to DreamFactory (support@dreamfactory.com or your DreamFactory contact), or share
  the attestation line of a month on a call. An acknowledgement DreamFactory sends back can be imported with
  `df:stats ack --file=` or `--line=`.

## Integrity and its limits

When a day is closed, its rows are written in a fixed canonical form, a digest of that form is stored and linked to
the previous day's digest (a hash chain), and the day is appended to the journal. `df:stats verify` recomputes the
digests and compares the chain with the journal. This detects accidental loss or edits of stored days, a damaged
journal, gaps in recording (days with no data, nodes that stopped recording, requests that could not be recorded) and other data
quality issues, which are listed in each day's quality block.

The limits are deliberate and worth knowing:

- The keys used for the chain are derived from the installation's own `APP_KEY` and database. Whoever administers
  the installation holds them and could rebuild the whole chain, so the chain shows consistency, not who made a
  change. Only a chain head that has left the installation (for example in an attestation line sent with a licence
  report) fixes the history up to that day.
- Encrypting the tables locally would not change this, so DreamFactory does not do it.
- `DF_STATS_ENVIRONMENT` is a declaration by the administrator. The environment facts next to it are signals
  computed from the installation's own settings and traffic; they describe the installation and decide nothing on
  it.
- After an `APP_KEY` change, `verify` reports from which day the new key is in use.
- On Kubernetes without a storage volume, the journal lives in the pod and is recreated with it; the database copy
  remains.

## Settings

All settings are optional; the defaults need no change. Set them in `.env` (Docker images copy them from the
container environment; see the df-docker and df-helm READMEs).

| Setting | Default | Meaning |
|---------|---------|---------|
| `DF_STATS_ENVIRONMENT` | `unspecified` | Declared environment: `production`, `non-production` or `unspecified`, or one of the aliases listed under [Declaring the environment](#declaring-the-environment). Set the same value on every node of an installation. |
| `DF_STATS_PATH` | `storage/framework/stats` | Buffer directory. Relative values resolve against the install root. |
| `DF_STATS_JOURNAL` | `true` | Keep the journal. |
| `DF_STATS_JOURNAL_PATH` | `storage/framework/stats-journal` | Journal directory. Keep it outside every file service root. |
| `DF_STATS_INLINE_FLUSH` | `auto` | When buffered requests are stored from web requests: `auto` (after the response on php-fpm and LiteSpeed, otherwise through the request to the server itself, see Platform notes), `always` (in the request that starts a new buffer file, on every server API) or `never` (always through the request to the server itself). The scheduler, administrator reads and `df:stats` commands store them too. |
| `DF_STATS_INTERNAL_BASE_URL` | empty | Origin DreamFactory uses to call itself, for example `http://127.0.0.1`. The installers and the Docker image set it. The request to the server itself (see Platform notes) is only sent to an IP address. |
| `DF_STATS_SEGMENT_CAP_MB` | `64` | Per-node limit of buffered, not yet stored requests, in MB; at least 64 (see [When something fails](#when-something-fails)). |
| `DF_STATS_RETENTION_DAYS` | `400` | Days the daily records are kept (minimum 400). |
| `DF_STATS_PROXY` | empty | Proxy for the daily licence report (`scheme://host:port`). Empty: `HTTPS_PROXY` (or `ALL_PROXY`) and `NO_PROXY` apply when the PHP process sees them (see [The daily licence report](#the-daily-licence-report)). |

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
  their own buffer directory; the buffer of a re-created container is picked up by the next one. `docker stop` stores
  what is buffered before the container ends, within the ten seconds Docker allows by default. The container's
  `/dev/shm` (64 MB unless `--shm-size` or `shm_size` says otherwise) is large enough.
- **Kubernetes (Helm)**: a `preStop` hook stores a pod's buffer before the pod stops. Enable the chart's optional
  storage volume to keep `storage/` across pod restarts. Each pod reads its namespace from the file
  `/var/run/secrets/kubernetes.io/serviceaccount/namespace` for its environment facts; only that file is read, never
  the rest of the directory.
- **Health checks**: point load balancer, orchestrator and uptime checks at `/status` (or `/`). Requests to these
  paths are not recorded. Checks pointed at an API path are recorded and counted under their own class (see
  [Request classes](#request-classes)).
- **Images**: do not serve requests or run `df:stats rollup` while building an image that contains a migrated system
  database. The first rollup creates the installation identity; an image built after one carries it, and every
  installation started from the image then shares it until `df:stats new-env` is run on each.
- **Several nodes on one system database**: each node buffers on its own; one node at a time rolls up, chosen through
  a lease row in the database.
- **Cached routes**: installations that run `php artisan route:cache` need `route:cache` (or `route:clear`) again
  after the upgrade, so the internal route used by the request to the server itself exists. Until then, buffered
  requests are stored by the scheduler, administrator reads and `df:stats` commands.
