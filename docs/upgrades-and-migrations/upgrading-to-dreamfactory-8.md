---
sidebar_position: 0
title: Upgrading to DreamFactory 8.0
id: upgrading-to-dreamfactory-8.0
description: "What to check and change when upgrading to DreamFactory 8.0: roles per app, sign-in limits, web server and PHP configuration, local file service folders, the scripting switch, session records and system API list options."
keywords: [DreamFactory 8.0, upgrade, DF_APP_ROLE_FALLBACK, df:app-role-report, DF_LOGIN_TRUSTED_PROXIES, DF_SCRIPTING_DISABLE, DF_FILE_ALLOW_APPLICATION_DIRECTORIES, token_record, nginx limit_req]
difficulty: "intermediate"
---

# Upgrading to DreamFactory 8.0

DreamFactory 8.0 is an in-place upgrade from any 7.x release. The commands are the ones in the [Minor Version Upgrade process](/upgrades-and-migrations/upgrading-and-migrating-dreamfactory#upgrade-process) (Linux), [Upgrading DreamFactory on Windows](/upgrades-and-migrations/upgrading-dreamfactory-on-windows) and [Upgrading your Docker instance](/getting-started/installing-dreamfactory/docker-installation#upgrading-your-docker-instance). This page lists what 8.0 changes for operators, who is affected, and what to do. Everything here applies to 8.0 and later releases.

If you are coming from 7.6.x or earlier, the [7.7.x](/upgrades-and-migrations/upgrading-and-migrating-dreamfactory#upgrading-to-77x) and [7.8.0](/upgrades-and-migrations/upgrading-and-migrating-dreamfactory#upgrading-to-780) notes apply as well.

## At a glance

| Change | Who is affected | What to do |
|---|---|---|
| [Roles are resolved per app](#roles-per-app) | Non-admin users of the admin UI, API Docs, File Manager and MCP OAuth sign-in; scheduled tasks that run as a user; AMQP and MQTT subscriptions; users of custom apps who only hold roles for other apps | Run `php artisan df:app-role-report` and assign roles for the apps users call |
| [Failed login limits](#login-attempt-limits) | Every instance; most of all instances behind a load balancer, reverse proxy, CDN or NAT | Set `DF_LOGIN_TRUSTED_PROXIES` behind a proxy; use a shared cache with several web nodes |
| [Web server request limits](#web-server-request-limits) | Docker images and servers set up by the Linux installers | Nothing for most installs; tune `DF_NGINX_LOGIN_*` or the site configuration for integrations that sign in often |
| [index.php is the only PHP script the web server runs](#front-controller-only) | Every install; servers with their own nginx or Apache site, and PHP settings in `public/.user.ini` | Update existing site configurations; move `.user.ini` settings to `php.ini` or `conf.d` |
| [Local file service folders](#local-file-services) | Local file services rooted inside the DreamFactory application folder | Move the root folder, or set `DF_FILE_ALLOW_APPLICATION_DIRECTORIES=true` |
| [Scripting switch](#scripting-switch) | Instances that set `DF_SCRIPTING_DISABLE` | Check the value; restart queue workers after changing it |
| [Session records and MCP OAuth tokens](#session-records) | Every instance | Run `php artisan migrate`; keep `APP_KEY` unchanged |
| [System API list options](#system-list-options) | Clients that send field aliases, column lists in `related`, or unusual filters to `/api/v2/system/*` | Check the requests listed below |

## Before you start {#before-you-start}

1. Back up `.env` and the system database, as in the [Pre-Upgrade Checklist](/upgrades-and-migrations/upgrading-and-migrating-dreamfactory#pre-upgrade-checklist).
2. Note who uses the admin UI, API Docs or File Manager without being an administrator, which scheduled tasks run as a user, and which apps your sign-in services (OAuth, OpenID Connect, Azure AD, LDAP, SAML) list in their **Role per App** list.
3. Note the addresses of any reverse proxy, load balancer or CDN in front of DreamFactory.
4. List your local file services and their root folders (`GET /api/v2/system/service?filter=type="local_file"`).
5. Check `public/.user.ini` and any `.user.ini` you added: their settings move to `php.ini` or a `conf.d` file.
6. If you keep your own nginx, Apache or IIS site configuration, plan to update it (see [Web server configuration](#front-controller-only)).
7. Commercial installs: request the 8.0 `composer.json`, `composer.json-dist` and `composer.lock` from DreamFactory support.

After the code update, run `php artisan migrate --force` and `php artisan config:clear`, then go through the sections below. `php artisan df:app-role-report` is read only and can run before users return.

## Roles are resolved per app {#roles-per-app}

Every API call is made through an app: the app whose API key the client sends. A signed-in user gets:

1. the role assigned to them **for that app** (Users > the user > Roles, or set by their sign-in service), otherwise
2. the app's **default role**, otherwise
3. no role. Calls to services are then refused with `403`.

A role assigned to a user for one app applies only to that app. Administrators are not affected: an administrator without role assignments has full access through any app. Calls made with only an API key (no user) use the app's default role, as before.

### Who needs a role for which app

| Where the user works | App | Role needed for |
|---|---|---|
| The admin UI, AI chat, and MCP services with OAuth sign-in (by default) | `admin` | `admin` |
| The API Docs tab, sending requests | `api_docs` | `api_docs` |
| File Manager | `file_manager` | `file_manager` |
| A scheduled task that runs as a user | the task's app | the task's app |
| An AMQP or MQTT subscription | the app used to subscribe | that app |
| Your own applications | the app whose API key they send | that app |

A role assigned to a user for an app applies to every call that user makes with that app's API key, from any client that has the key. The keys of the built-in `admin`, `api_docs` and `file_manager` apps are the same on every installation, so assign end users roles for the apps they use, and give the built-in apps a default role only if every user may have it.

A user without a role for the app can still sign in, read their profile and change their password. The admin UI then shows a notice that names the `admin` app, and calls to services answer `403`.

### Users who sign in through a sign-in service

Users created by an OAuth, OpenID Connect, Azure AD, LDAP or SAML service get their roles from that service each time they sign in:

- Google, OpenID Connect and Azure AD services replace all of the user's role assignments. A default role, or a role from group mapping, is given for every app, and the Role per App list is not used.
- Other services replace the assignments for the apps in their **Role per App** list, and give their default role for every app the list does not name.

For these users, add the app (for example `admin`, `api_docs`, `file_manager` or a scheduled task's app) to the service's Role per App list. A role assigned to them under Users can be replaced at their next sign-in.

### Find the users who need a role

```bash
php artisan df:app-role-report
php artisan df:app-role-report --app=admin
```

The report is read only. Without options it lists, for each app, its default role, the number of users who have roles for other apps but none for it, and how many of them come from a sign-in service. With `--app=<name>` it lists those users with their sign-in provider, the role they got in 7.x releases and the role they get now. It also lists scheduled tasks that run as a user who has no role for the task's app.

To keep a user's access, assign the role for the app under **Users > Roles**, add the app to the sign-in service's Role per App list, or run the task through an app the user has a role for.

### `DF_APP_ROLE_FALLBACK`: a setting for the transition

| Setting | Default | Meaning |
|---|---|---|
| `DF_APP_ROLE_FALLBACK` | `false` | `true`: a user with no role for the app in use, calling through an app without a default role, gets the role of their earliest role assignment for another app (the 7.x lookup). An app's default role is still used first. |

Set it in `.env` and run `php artisan config:clear` (Docker: container environment, see [Docker settings](/getting-started/installing-dreamfactory/docker-installation#dreamfactory-80-settings)). The setting applies to calls through every app, including the built-in apps whose keys are the same on every installation. Use it only while you assign roles, then set it back to `false`. While it is `true`, users with roles for other apps get the 7.x role, and neither the message nor the log warning below appears for them.

### Messages

A call refused because the signed-in user has no role for the app in use answers `403` with:

> No role is assigned to user '&lt;email&gt;' for app '&lt;app&gt;', and the app has no default role. A role assigned to a user for another app applies only to that app. An administrator can assign the user a role for this app under Users (the user's Roles list), or, for users who sign in through a sign-in service, in that service's Role per App list.

For an administrator with restricted access (an admin with role assignments) the message says `admin '<email>'` and ends with "An administrator can change this admin's access under Admins." The same text is returned for HTTP Basic authentication with an API key, and carried by calls that scheduled tasks, scripts and AMQP or MQTT subscriptions make to other services. Clients should rely on the `403` status, not on the message text.

When the user has roles for other apps, the server log gets a warning, at most once an hour for each user and app:

```text
User id <U> has roles for other apps but none for app '<app>' (id <A>), and the app has no default role, so the request was refused. Assign the user a role for this app under Users, or in the Role per App list of the user's sign-in service. To list the users of this app without a role for it, run: php artisan df:app-role-report --app='<app>'. During a transition, DF_APP_ROLE_FALLBACK=true gives these users the role of their earliest role assignment, as in 7.x releases.
```

Other places that show the same information:

- **Scheduled tasks** log a warning and print it in the task output: "Scheduled task runs as user '&lt;email&gt;' (id &lt;U&gt;) through app '&lt;app&gt;' (id &lt;A&gt;), but no role is assigned to the user for this app and the app has no default role. Calls that the task's script makes to other services are refused. Assign the user a role for this app, or run the task through an app the user has a role for." A task that runs through an app only gets "Scheduled task runs through app '&lt;app&gt;' (id &lt;A&gt;), which has no default role. …"
- **MCP services** with Require role access on answer "Forbidden: no access to MCP service '&lt;service&gt;'." followed by the message above and "The role also needs access to this MCP service."
- **The admin UI** shows: "No role is assigned to you for the admin app ('admin'), and the app has no default role, so pages here cannot load data." with the steps for an administrator.

See [Role Based Access Control](/Security/role-based-access#roles-for-each-app) for how roles, apps and users fit together.

## Failed login limits {#login-attempt-limits}

DreamFactory counts failed credential checks and refuses further attempts for a while once a limit is reached. This applies to every deployment type, including Windows and Apache. Counted are sign-ins at `user/session` and `system/admin/session`, HTTP Basic authentication, current-password checks on password and email changes, LDAP and Active Directory sign-ins, alternate authentication, and password reset answers (in a counter of their own, so wrong answers do not refuse the account's sign-ins).

| Setting | Default | Meaning |
|---|---|---|
| `DF_LOGIN_MAX_ATTEMPTS` | `5` | Failed attempts per account and client address within the window. `0` turns this limit off. |
| `DF_LOGIN_MAX_ATTEMPTS_PER_IP` | `100` | Failed attempts per client address across all accounts within the window. `0` turns this limit off. |
| `DF_LOGIN_DECAY_SECONDS` | `60` | Length of the window in seconds, counted from the first failed attempt. |
| `DF_LOGIN_TRUSTED_PROXIES` | empty | Addresses or CIDR ranges of the proxies in front of DreamFactory. See [Proxies, load balancers and CDNs](#proxies). |

- Once a limit is reached, the next attempts answer `429 Too Many Requests` with a `Retry-After` header and the message `Too many failed attempts. Please try again in N seconds.`, without checking the credential.
- Successful sign-ins are not counted and reset the account's count.
- Login names are compared the way the system database compares them, so changes in case or accents count as the same account. The user sign-in and the admin sign-in count separately.
- IPv6 clients are counted per /64 network.
- When a limit is reached, the log says so: `Login attempt limit reached for an account from client address …` (or `for all accounts`).
- An email, user name or password sent as something other than text (for example a JSON list) answers `400`.

See [Sign-in Limits](/Security/sign-in-limits) for examples, log messages and troubleshooting.

### Several web nodes

The counters are kept in the application cache (`CACHE_STORE`). With several web nodes or containers, use a cache store they share, such as Redis or Memcached; otherwise each node counts on its own and the limits apply per node.

## Web server request limits {#web-server-request-limits}

The nginx configuration in the Docker image and the nginx sites the Linux installers write also limit how many sign-in and password requests each client address can send, before they reach PHP: `POST` to `user/session` and `system/admin/session`; `POST`, `PUT` and `PATCH` to `user/password`, `system/admin/password`, `user/profile`, `system/admin/profile` and `user/register`; and `POST` to `/mcp/<service>/login`, `/aauth/interact` and `/aauth/grants`. Session checks, token refreshes, sign-outs and other API calls are not counted.

By default a client address can send 10 of these requests per second, with bursts of up to 20 more, and have 10 in progress at the same time. Requests with HTTP Basic credentials count toward the 10 in progress on any path. Over a limit, nginx answers `429` with `Retry-After: 1` and `Too many sign-in or password requests from this address. Please wait a moment and try again.`

| Deployment | What to do |
|---|---|
| Docker image | Nothing by default. Tune with `DF_NGINX_LOGIN_RATE` (`10r/s`), `DF_NGINX_LOGIN_BURST` (`20`) and `DF_NGINX_LOGIN_CONN` (`10`); `0` or `off` turns a limit off. |
| Helm | The chart runs the Docker image; add the `DF_NGINX_LOGIN_*` variables to the deployment's environment if you need other values. |
| New servers from the Linux installers | Nothing by default. The values are in the site configuration. |
| Existing nginx servers | The upgrade does not change files under `/etc/nginx`. Add the lines shown in [Sign-in Limits](/Security/sign-in-limits#linux-servers-built-with-the-installer) and remove the older `zone=mylimit` lines and session `location` blocks. |
| Apache, IIS | The failed login limits apply; the web server adds no request limits unless you add a module such as mod_qos or IIS Dynamic IP Restrictions. |

Integrations that sign in many users at once from one address, or send many calls at once with HTTP Basic credentials, may need higher values, or can sign in once and send the session token. See [Sign-in Limits](/Security/sign-in-limits) for the details.

## Proxies, load balancers and CDNs {#proxies}

Behind a reverse proxy, load balancer, CDN or Kubernetes ingress, every request arrives from the proxy's address, so all clients share one set of limits: once `DF_LOGIN_MAX_ATTEMPTS_PER_IP` failed attempts from all users together are reached, sign-ins from everyone behind the proxy answer `429` until the window ends. List the proxies:

```bash
DF_LOGIN_TRUSTED_PROXIES=10.201.0.10,192.168.1.0/28
```

- For requests from a listed address, the client is the last address in `X-Forwarded-For` that is not listed. List only the proxies themselves; behind a chain of proxies (a CDN in front of a load balancer), list every proxy in the chain.
- `*` trusts whatever address a request comes from and takes the last `X-Forwarded-For` address. Use it only when clients can reach DreamFactory through the proxy alone.
- Host names are not resolved; such entries are ignored and named in a log warning.
- PHP keeps getting the connecting address as `REMOTE_ADDR`; the setting changes only the address the limits count.
- In the Docker image the entrypoint applies the same list to nginx. On installer-built servers, uncomment the `real_ip_*` lines in the site with one `set_real_ip_from` line per proxy.
- **Cloudflare**: list Cloudflare's published ranges ([cloudflare.com/ips](https://www.cloudflare.com/ips/), IPv4 and IPv6) together with any proxy between Cloudflare and DreamFactory, and update the list when Cloudflare publishes new ranges.
- With several nodes, each node's nginx counts on its own, while the failed login limits are shared through a shared cache.
- AAuth reads its own `DF_AAUTH_TRUSTED_PROXIES`; behind a proxy, set both to the same addresses.

See [Sign-in Limits](/Security/sign-in-limits#behind-a-reverse-proxy-load-balancer-or-cdn).

## index.php is the only PHP script the web server runs {#front-controller-only}

The web server configurations DreamFactory ships run `public/index.php` as the only PHP script: the Docker image, the nginx and Apache sites the Linux installers write, `public/.htaccess`, `public/web.config` (IIS), the sample nginx and Apache configurations, the buildpack nginx configuration and `server.php` (`php artisan serve`). Other paths ending in `.php` and dotfiles (except `/.well-known/`) go to the front controller like any other route, so a file placed in `public` with a PHP name answers `404` from DreamFactory. File service URLs that end in `.php`, such as `/api/v2/files/app.php`, work as before.

PHP set up by the installers (Linux and Windows), by the Docker image and behind the sample configurations reads its settings from `php.ini` and `conf.d` only: per-directory `.user.ini` files are not read (`user_ini.filename` is empty).

What to do:

- **Docker**: rebuild the image; the new site configuration comes with it. If you mount your own site configuration, apply the same `location` blocks (see the df-docker README).
- **Apache with `public/.htaccess`**: the new rules arrive with the code update. The installer and sample sites use `AllowOverride None` with the rules inline and need `mod_rewrite` (`sudo a2enmod rewrite`).
- **IIS**: the new rules arrive with `public/web.config`. If you replaced `web.config`, merge the `Front controller only`, `Dotfiles to front controller` and `Folder index to front controller` rules.
- **nginx servers set up by an earlier installer, or by hand**: the upgrade does not change files under `/etc/nginx`. Replace the `location ~ \.php$` block with the three blocks shown on [Web Server](/getting-started/optimizing-dreamfactory/web-server#the-shipped-virtual-host), then `sudo nginx -t && sudo systemctl reload nginx`.
- **`.user.ini` settings**: move them into `php.ini` or a file in PHP's `conf.d` folder (for example `/etc/php/8.5/fpm/conf.d/99-dreamfactory.ini`), add `user_ini.filename =` there, and restart PHP-FPM (or Apache with `mod_php`, or IIS). Check the values PHP-FPM uses with `php-fpm8.5 -i | grep -E 'user_ini|memory_limit|upload_max'` (`php-fpm -i` on RHEL-family systems).

## Local file service folders {#local-file-services}

A local file service's root folder can be:

- any folder outside the DreamFactory application folder that does not contain it;
- a folder inside `storage` (a relative root such as `app/uploads` is inside `storage`), except the storage folder itself and the folders DreamFactory uses for its own files: `storage/framework`, `storage/databases`, `storage/scripting` and `storage/bootstrap`;
- a folder inside `public`.

Other folders inside the application folder (such as `vendor`, `config` or the application folder itself) are refused. Saving such a service answers `400` with the reason, for example `The root folder may not be inside the application directory /opt/dreamfactory, except under /opt/dreamfactory/storage or /opt/dreamfactory/public.` An existing service with such a root answers `500` with `Local file service folder mis-configured. <reason> Please check configuration for file service - <name>.` until its root is moved.

| Setting | Default | Meaning |
|---|---|---|
| `DF_FILE_ALLOW_APPLICATION_DIRECTORIES` | `false` | `true` allows root folders anywhere inside the application folder. |

Files the web server runs or reads as configuration (PHP scripts such as `.php`, `.phtml` or `.phar`, and `.htaccess`, `.htpasswd`, `.user.ini`, `web.config`) are not written into `public`, or into folders linked from it, by uploads, moves, copies or zip extraction. Such a write answers `400` with `Files named '<name>' cannot be stored in the public web folder.` Other files in `public` (static sites, `index.html`, images) work as before. Paths are resolved through symbolic links before these checks.

With `DF_SCRIPTING_DISABLE=all`, the root folder must be inside the storage folder and `DF_FILE_ALLOW_APPLICATION_DIRECTORIES` does not apply (see [the scripting switch](#scripting-switch)).

## The scripting switch: `DF_SCRIPTING_DISABLE` {#scripting-switch}

Scripting stays on by default. `DF_SCRIPTING_DISABLE` turns script engines off for scripted services and event scripts, and can be changed at any time.

| Value | Engines turned off |
|---|---|
| empty or not set (default), `false`, `0`, `no`, `off` | none |
| `all` (anywhere in the list), or `true`, `1`, `yes`, `on` as the whole value | every engine, including engines added by other packages |
| `php` | PHP |
| `nodejs` | Node.js |
| `python` or `python3` | both Python engines |
| `python2` | the legacy `python` engine only |

Names are separated by commas or spaces and compared without regard to case; `php,nodejs` turns off both. A name joined from others with `-` or `_` (`php-nodejs`) counts as each of them. Other names, such as `php7` or `node`, are ignored and noted once in the log. Only `all` turns scripting off entirely: a list limits which languages can be used.

While an engine is off:

- calls to its scripted services, and API calls that trigger its active event scripts, answer `503` (also before a cached response or a queued job);
- its scripted services and active event scripts cannot be created or have their script saved (`503`); event scripts can be saved inactive, services can be switched off with `PATCH /api/v2/system/service/{id}` and `{"is_active": false}`, and both can be listed, viewed and deleted;
- `GET /api/v2/system/script_type` lists only the engines that are on, and the admin UI offers only those. Editors of scripts of a turned-off engine show a notice such as "The Node.js script engine is turned off on this instance (DF_SCRIPTING_DISABLE). While this script is active, API calls that trigger it answer 503."

### What `all` also covers

With `all`, service settings that start a program, load native code, call PHP functions named in a configuration, or use files at a path chosen in a service configuration are refused with `503`, when the configuration is saved and when the service runs. The message names the setting, in the form `<setting> is not available while all scripting is disabled for this instance.`

- Email: a mail command in a local email service (the instance's default command is used).
- SQLite: database files outside the SQLite storage folder (`DF_SQLITE_STORAGE`), and statements with `ATTACH` or `VACUUM INTO`.
- MySQL, MariaDB, SingleStore: the driver options `PDO::MYSQL_ATTR_LOCAL_INFILE` and `PDO::MYSQL_ATTR_LOCAL_INFILE_DIRECTORY`.
- PostgreSQL, AlloyDB, Redshift: host, port and SSL mode values with spaces, `;`, quotes or backslashes; database, charset and application name values with quotes or backslashes.
- SAP HANA, Databricks, Trino: ODBC driver paths other than the installed driver (registered driver names work), and driver names or connection values with `;`, `{`, `}` or line breaks.
- Snowflake: `;` in the hostname, account, database, schema, warehouse or role; private key files other than an uploaded file or a file in the storage folder.
- MongoDB and GridFS: the `autoEncryption` driver option.
- SOAP: the `typemap` and `classmap` options; WSDLs other than http(s) URLs or files in `storage/wsdl`.
- HTTP (RWS) and CouchDB: URLs other than http and https, and cURL options that use files, sockets or engines of the instance, set the URL or protocols, or take a callback. Timeouts, proxies and TLS options work as before.
- BigQuery: client options other than plain values, and credentials whose credential source reads a local file, runs a program or uses a certificate.
- Local file services: root folders outside the storage folder.
- MCP services: function tools, which are not sent to the data daemon and cannot be saved enabled.

Calls to services whose settings are refused answer `503` when the service connects or runs, until the settings are changed or the switch is unset; they work again as soon as it is unset.

### Turning scripting off or on

DreamFactory reads the value from `.env` (PHP-FPM and cron do not pass the process environment on). Before turning an engine off, switch off the event scripts that use it (`GET /api/v2/system/event_script?filter=type="php"`): an active one makes the API calls it is attached to answer `503`, and a script on a sign-in event such as `system.admin.session.post.pre_process` keeps administrators from signing in.

| Deployment | Turn off | Turn back on |
|---|---|---|
| Linux (installer, nginx or Apache) | Add `DF_SCRIPTING_DISABLE=all` to `/opt/dreamfactory/.env` (in double quotes if the value has spaces), then run `php artisan config:clear` (or `php artisan config:cache` if you cache configuration), reload PHP-FPM (`sudo systemctl reload php8.5-fpm`, or `php-fpm` on RHEL-family systems; Apache with `mod_php`: `sudo systemctl reload apache2` or `httpd`) and run `php artisan queue:restart` | Set `DF_SCRIPTING_DISABLE=false` (or remove the line) and run the same commands |
| Docker | Set `DF_SCRIPTING_DISABLE: "all"` in the `web` service's `environment` in `docker-compose.yml`, then `docker compose up -d`. The entrypoint writes it to `.env` on every start. | Set it to `"false"` and run `docker compose up -d`. A `false` value is written to `.env` on every start, also when the container is only restarted. |
| Helm / Kubernetes | Add `- name: DF_SCRIPTING_DISABLE` with `value: "all"` to the container's `env` list in `templates/dreamfactory-deployment.yaml` and run `helm upgrade`; the pods are replaced with the new value. For a quick change, `kubectl set env deployment/<name> DF_SCRIPTING_DISABLE=all` does the same until the next `helm upgrade`. | Set the value to `"false"` the same way |
| Windows (IIS) | Add `DF_SCRIPTING_DISABLE=all` to `.env` in the DreamFactory folder, run `php artisan config:clear`, then `iisreset` (or recycle the site's application pool) | Set it to `false` and run the same commands |

Queue workers read the setting when they start; `php artisan queue:restart` makes them pick up the change.

If an event script blocks sign-in, either remove the setting for a moment and switch the script off, or set `is_active` to `0` for the script in the `event_script` table and run `php artisan cache:clear`.

## Session records and MCP OAuth tokens {#session-records}

Signed-in sessions are recorded in a new `token_record` table by token id (`jti`) with their issue and expiry times; the token itself is not stored. Ending a user's sessions (password change, deactivation) works from these records, including sessions that have expired but can still be refreshed. A record is kept until the end of its session's refresh period (`DF_JWT_REFRESH_TTL`, default 20160 minutes; with `0`, records end when the session expires).

- `php artisan migrate` carries the sessions listed in `token_map` over to `token_record`, so nobody is signed out by the upgrade. It runs in a few short statements (about one second for 20,000 sessions on MySQL). `token_map` stays in place for earlier versions that share the database.
- Sign-in, refresh and sign-out keep working before the migration has run; sessions are then not recorded and a warning is logged.

MCP OAuth access tokens, refresh tokens and authorization codes are stored as SHA-256 digests, and the DreamFactory session behind each grant is encrypted with `APP_KEY`. The migration converts existing grants, so connected MCP clients keep working. Keep `APP_KEY` unchanged: a new key ends existing MCP grants, and clients connect again.

## System API list options {#system-list-options}

List options on system resources (`/api/v2/system/*`, such as `user`, `app`, `role`, `service`, `event_script`) are checked and bound as query parameters:

- `ids`: integer keys take whole numbers only; string keys (such as event script names) work with or without quotes.
- `filter`: values are compared as literals. The no-argument functions `NOW()`, `CURDATE()`, `CURTIME()`, `UUID()`, `CURRENT_TIMESTAMP()`, `CURRENT_DATE()`, `CURRENT_TIME()`, `GETDATE()`, `GETUTCDATE()`, `NEWID()`, `SYSDATE()` and `SYSDATETIME()` work as written, as for SQL database services. `is_active = true`, named `params`, `:user_id` and `(a = 1 OR b = 2)` work on every system database.
- `fields`: `*` or column names, optionally with the resource's table name (`user.email`).
- `related`: relation names or dot paths of relation names (`role_by_role_id.lookup_by_role_id`), as a string or a list.
- Fields a resource leaves out of its records (for users and admins: the password, remember token, password reset answer, confirmation code and admin flag; for global lookups `app_id`, `role_id` and `user_id`) are skipped in `fields` and in related records, and cannot be used in `filter`, `order` or `group`. The primary key can always be used.

These requests answer `400`:

| Request | Message |
|---|---|
| A field alias or expression in `fields` (`email AS mail`, `COUNT(*)`) | `Invalid or unparsable field in fields request: '<field>'` |
| A name in `related` that is not a relation, or a column list | `Unknown relationship: <name>` |
| `filter`, `order` or `group` on a field the resource leaves out of its records | names the field |
| Parentheses that do not form complete groups | `Unbalanced parentheses in filter request.` |
| A `filter` given as a list or an object | `The filter must be a string, e.g. name = 'x'.` |
| The `NOR` operator | `Logical operator 'NOR' is not supported in this filter.` |
| A named filter param whose value is a list or an object | `Filter parameter '<name>' must be a single value.` |
| An invalid date in a filter | `Field '<name>' must be a valid date or time.` |
| An integer id that is not a whole number | `Record identifier '<id>' is not a valid integer.` |
| `PATCH` or `DELETE` by filter with an empty filter and no records | `No filter or records given for the request.` |

On `POST` and `PATCH`, `fields` and `related` are checked when the response is built, after the records are saved, so check new values with a `GET` first. The admin UI and the System API MCP server send only accepted values. Database services (`/api/v2/<db>/_table/...`) are not affected by this section.

## New and changed settings

| Setting | Default | Section |
|---|---|---|
| `DF_APP_ROLE_FALLBACK` | `false` | [Roles per app](#roles-per-app) |
| `DF_LOGIN_MAX_ATTEMPTS` | `5` | [Failed login limits](#login-attempt-limits) |
| `DF_LOGIN_MAX_ATTEMPTS_PER_IP` | `100` | [Failed login limits](#login-attempt-limits) |
| `DF_LOGIN_DECAY_SECONDS` | `60` | [Failed login limits](#login-attempt-limits) |
| `DF_LOGIN_TRUSTED_PROXIES` | empty | [Proxies](#proxies) |
| `DF_NGINX_LOGIN_RATE`, `DF_NGINX_LOGIN_BURST`, `DF_NGINX_LOGIN_CONN` | `10r/s`, `20`, `10` | [Web server request limits](#web-server-request-limits) (Docker image) |
| `DF_FILE_ALLOW_APPLICATION_DIRECTORIES` | `false` | [Local file service folders](#local-file-services) |
| `DF_SCRIPTING_DISABLE` | empty | [Scripting switch](#scripting-switch) (accepted values changed) |
| `DF_JWT_REFRESH_TTL` | `20160` | [Session records](#session-records) (also sets how long session records are kept) |
| `APP_KEY` | – | [Session records](#session-records) (also encrypts MCP OAuth sessions) |

Set them in `.env` and run `php artisan config:clear`. The Docker image writes the ones you set in the container environment to `.env` on every start; see [Docker settings](/getting-started/installing-dreamfactory/docker-installation#dreamfactory-80-settings).

## After the upgrade

1. `php artisan migrate:status` shows every migration as `Ran`.
2. `php artisan df:app-role-report` lists no users you still need to give a role, or `DF_APP_ROLE_FALLBACK=true` is set while you assign them.
3. A non-admin user signs in to the admin UI (or your app) and loads data without the role notice.
4. Behind a proxy, a few wrong passwords from one client do not refuse sign-ins from other clients.
5. Local file services answer `GET /api/v2/<service>/`.
6. A request to `/index.php` works and a test file such as `public/check.php` answers `404` (delete the file afterwards).
7. `GET /api/v2/system/script_type` lists the engines you expect.
