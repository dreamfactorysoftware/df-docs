---
sidebar_position: 2.5
title: Sign-in Limits
id: sign-in-limits
description: "Limits on failed sign-ins and on sign-in requests in DreamFactory 8.0 and later: settings, reverse proxies, load balancers, CDNs and Cloudflare, shared cache for several nodes, and 429 responses with Retry-After."
keywords: [sign-in limits, login attempts, failed logins, 429, Retry-After, DF_LOGIN_MAX_ATTEMPTS, DF_LOGIN_TRUSTED_PROXIES, DF_NGINX_LOGIN_RATE, nginx limit_req, X-Forwarded-For, Cloudflare]
difficulty: intermediate
---

# Sign-in Limits

DreamFactory 8.0 and later limit sign-ins at two levels. Both are on by default.

| Level | What it counts | Configured in | Answer over the limit |
|---|---|---|---|
| [Failed sign-in limits](#failed-sign-in-limits) (DreamFactory) | Failed credential checks, per account and client address, and per client address | `.env`: `DF_LOGIN_*` | `429` with `Retry-After: <seconds left>` and `Too many failed attempts. Please try again in N seconds.` |
| [Web server request limits](#web-server-request-limits) (nginx) | Sign-in and password requests per client address, per second and at the same time | Docker image: `DF_NGINX_LOGIN_*`. Installer-built servers: the nginx site configuration | `429` with `Retry-After: 1` and `Too many sign-in or password requests from this address. Please wait a moment and try again.` |

Both are separate from the [API rate limits](/Security/rate-limiting) you create under **Security > Rate Limiting**, which count API calls by user, role, service or endpoint.

## Failed sign-in limits

DreamFactory counts failed credential checks for:

- `POST /api/v2/user/session` and `POST /api/v2/system/admin/session`;
- HTTP Basic authentication on any API call;
- the current password on a password change (`old_password`) and on an email change (`current_password`);
- LDAP and Active Directory sign-ins;
- alternate authentication sign-ins, counted per database service and user name;
- wrong answers to the password reset question, in a counter of their own, so that they do not count against the account's sign-ins.

Each failed check counts toward two limits:

| Setting | Default | Meaning |
|---|---|---|
| `DF_LOGIN_MAX_ATTEMPTS` | `5` | Failed attempts allowed per account and client address within the window. `0` turns this limit off. |
| `DF_LOGIN_MAX_ATTEMPTS_PER_IP` | `100` | Failed attempts allowed per client address, all accounts together, within the window. `0` turns this limit off. |
| `DF_LOGIN_DECAY_SECONDS` | `60` | Length of the window in seconds, counted from the first failed attempt in it. |
| `DF_LOGIN_TRUSTED_PROXIES` | empty | Addresses or CIDR ranges of reverse proxies, load balancers or CDNs in front of DreamFactory. See [Behind a reverse proxy, load balancer or CDN](#behind-a-reverse-proxy-load-balancer-or-cdn). |

A value that is not a whole number uses the default. Once a limit is reached, further attempts get `429 Too Many Requests` until the window ends, and the credential is not checked:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 42
Content-Type: application/json

{"error":{"code":429,"context":null,"message":"Too many failed attempts. Please try again in 42 seconds.","status_code":429}}
```

How attempts are counted:

- Successful sign-ins are not counted, and they clear the account's count for that client address. Clients that sign in with valid credentials on every call are not affected.
- The user sign-in and the admin sign-in count separately. The admin app tries the user sign-in first, and that does not use up the admin sign-in's attempts.
- Login names are counted the way the system database compares them: differences in case, accents, full-width forms, digits of other scripts and invisible characters count as the same account.
- The account is the login name the check receives. HTTP Basic authentication always uses the email, while `user/session` uses the user name when `DF_LOGIN_ATTRIBUTE=username`; the two count under separate account counters, and the client address limit covers both.
- IPv6 clients are counted per `/64` network.
- An email, user name or password that is not text, such as a JSON list, gets `400 Bad Request`. Numbers are accepted as their text.

The existing limit on password reset answers (5 per 15 minutes) still applies. It uses the same client address as these limits.

When a limit is reached, DreamFactory logs a warning, for example `Login attempt limit reached for all accounts from client address 203.0.113.9; further attempts are refused for up to 60 seconds.` When the client address limit is reached for requests that carry `X-Forwarded-For` from an address that is not listed in `DF_LOGIN_TRUSTED_PROXIES`, the warning adds: `Requests from this address carry X-Forwarded-For. If it is a proxy or load balancer, list it in DF_LOGIN_TRUSTED_PROXIES so that its clients are counted separately.`

To change a setting, edit `.env` (Docker: the container environment, see [Docker](#docker-image)), then run `php artisan config:clear`. To clear the counters at once, for example after a test, run `php artisan cache:clear`.

### Behind a reverse proxy, load balancer or CDN

Requests that come through a proxy all arrive from the proxy's address. Without `DF_LOGIN_TRUSTED_PROXIES`, every client behind the proxy shares one client address: once `DF_LOGIN_MAX_ATTEMPTS_PER_IP` failed attempts from all users together are reached in a window, sign-ins from everyone behind the proxy get `429` until the window ends.

List the proxy addresses or CIDR ranges in `.env`, comma-separated:

```bash
DF_LOGIN_TRUSTED_PROXIES=10.0.0.5,10.0.1.0/24
```

- For requests from a listed address, the client address is read from `X-Forwarded-For`: the right-most address that is not listed. Ports and brackets, such as `203.0.113.9:51234` or `[2001:db8::5]:443`, are accepted.
- List only the addresses of the proxies themselves: every address in a listed range is taken as a proxy.
- Behind a chain of proxies, such as a CDN in front of a load balancer, list every proxy in the chain.
- `*` (or `**`) trusts whatever address a request comes from and takes the right-most `X-Forwarded-For` address as the client, as Laravel's `TrustProxies` does. Use it only when clients can reach DreamFactory through the proxy alone.
- Host names are not resolved. Entries that are not an IP address or CIDR range are left out, and the log names them in a warning.
- With an empty setting, `X-Forwarded-For` is not used for these limits.
- AAuth reads its own `DF_AAUTH_TRUSTED_PROXIES` for its request limits (addresses and CIDR ranges only, no `*`). Behind a proxy, set both to the same proxy addresses.

When you cannot list the proxies, raise `DF_LOGIN_MAX_ATTEMPTS_PER_IP` or set it to `0`. The per-account limit still applies.

#### Cloudflare

Add Cloudflare's published address ranges ([cloudflare.com/ips](https://www.cloudflare.com/ips/), IPv4 and IPv6) to `DF_LOGIN_TRUSTED_PROXIES`, together with the address of any proxy or load balancer between Cloudflare and DreamFactory. Cloudflare adds the visitor's address to `X-Forwarded-For`, so visitors are counted separately. Update the list when Cloudflare publishes new ranges.

### Several web nodes

The counters are kept in the application cache (`CACHE_STORE`). When several web nodes serve one instance, point them all at a shared cache store such as Redis or Memcached. With a cache of their own (for example `file`), each node counts on its own, and the limits apply per node.

## Web server request limits

The nginx configurations in the DreamFactory Docker image, the nginx sites written by the Linux installers, and the sample nginx configuration limit the sign-in and password requests each client address can send. nginx counts:

- `POST` requests to `user/session` and `system/admin/session`;
- `POST`, `PUT` and `PATCH` requests to `user/password`, `system/admin/password`, `user/profile`, `system/admin/profile` and `user/register`;
- under `/api/`, or another one-segment prefix set with `DF_API_ROUTE_PREFIX`, with any API version, with or without `/index.php`, a trailing slash or a query string;
- `POST` requests to `/mcp/<service>/login`, `/aauth/interact` and `/aauth/grants`.

Session checks (`GET`), token refreshes (`PUT` on a session), sign-outs, profile reads and all other requests are not counted.

By default a client address may send 10 of these requests per second, with bursts of up to 20 more, and 10 at the same time. DreamFactory checks HTTP Basic credentials (`Authorization: Basic`) like a sign-in on every API call, so requests that carry them count toward the limit of 10 at the same time on any path. They are not counted toward the rate.

Requests over a limit get `429` from nginx and do not reach PHP:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 1
Content-Type: application/json

{"error":{"code":429,"context":null,"message":"Too many sign-in or password requests from this address. Please wait a moment and try again.","status_code":429}}
```

The requests that pass are subject to the [failed sign-in limits](#failed-sign-in-limits), whose `429` responses reach the client unchanged. nginx records requests over a limit in its error log at the `warn` level. The default `error_log` level, `error`, leaves them out.

### Docker image

The entrypoint writes these settings into the nginx site configuration on every container start:

| Setting | Default | Meaning |
|---|---|---|
| `DF_NGINX_LOGIN_RATE` | `10r/s` | Sign-in and password requests per client address that nginx accepts, per second (`10` or `10r/s`) or per minute (`600r/m`). `0` or `off` turns the rate limit off. |
| `DF_NGINX_LOGIN_BURST` | `20` | Requests above the rate accepted at once from one client address. `0` or `off` accepts none above the rate. |
| `DF_NGINX_LOGIN_CONN` | `10` | Sign-in and password requests, and requests with HTTP Basic credentials on any path, from one client address in progress at the same time. `0` or `off` turns this limit off. |

Set them in the `environment` of the `web` service in `docker-compose.yml`, then run `docker compose up -d`, which re-creates the container. `docker compose restart` keeps the old environment. The container log shows the limits in effect, for example `Sign-in request limits per client address: rate 10r/s, burst 20, concurrent 10`. A value the entrypoint cannot use is replaced by the default, with a warning in the container log.

When `DF_LOGIN_TRUSTED_PROXIES` is set, the entrypoint also configures nginx to count each client behind those proxies by `X-Forwarded-For`, with the same rules as the failed sign-in limits. PHP keeps getting the connecting address. When the setting is empty, the container log says: `Sign-in request limits count each connecting address. Behind a reverse proxy, load balancer or CDN, list its addresses in DF_LOGIN_TRUSTED_PROXIES so that each client is counted separately`.

With `*` in `DF_LOGIN_TRUSTED_PROXIES`, nginx uses the last `X-Forwarded-For` address only, also when other entries are listed next to `*`; the entrypoint prints a warning then. Behind a chain of proxies, list the address of every proxy in the chain without `*`.

Each container's nginx counts on its own. With several DreamFactory containers behind a load balancer, a client can reach the nginx limits at each container, while the failed sign-in limits are shared through the cache.

### Linux servers built with the installer

The nginx site the installer writes (`/etc/nginx/sites-available/default` on Ubuntu and Debian, `/etc/nginx/conf.d/dreamfactory.conf` on RHEL-family systems and Fedora) has the limits as static values:

- To change a limit, edit `rate=` on the `limit_req_zone` line, `burst=` on the `limit_req` line, or the number on the `limit_conn` line.
- To turn a limit off, comment out its `limit_req` or `limit_conn` line.
- Then run `sudo nginx -t && sudo systemctl reload nginx`.

The installer writes the site during installation only. To add the limits to a server installed with an earlier installer, add these lines to the site configuration. Above the `server` block:

```nginx
map "$request_method $uri" $df_login_client {
  default "";
  "~*^POST (/index\.php)?(/[^/]+)?/(v[0-9.]+/)?(user|system/admin)/session(/.*)?$" $binary_remote_addr;
  "~*^(POST|PUT|PATCH) (/index\.php)?(/[^/]+)?/(v[0-9.]+/)?(user|system/admin)/(password|profile|register)(/.*)?$" $binary_remote_addr;
  "~*^POST (/index\.php)?/mcp/[^/]+/login/?$" $binary_remote_addr;
  "~*^POST (/index\.php)?/aauth/(interact|grants)(/.*)?$" $binary_remote_addr;
}
map $http_authorization $df_login_conn_client {
  default $df_login_client;
  "~*^basic " $binary_remote_addr;
}
limit_req_zone $df_login_client zone=df_login_rate:10m rate=10r/s;
limit_conn_zone $df_login_conn_client zone=df_login_conn:10m;
```

Inside the `server` block:

```nginx
  limit_req zone=df_login_rate burst=20 nodelay;
  limit_conn df_login_conn 10;
  limit_req_status 599;
  limit_conn_status 599;
  limit_req_log_level warn;
  limit_conn_log_level warn;
  error_page 599 = @df_login_limited;
  # Behind a reverse proxy, load balancer or CDN, uncomment these lines with one
  # set_real_ip_from line per proxy address or range, and list the same entries in
  # DF_LOGIN_TRUSTED_PROXIES in .env.
  #real_ip_header X-Forwarded-For;
  #real_ip_recursive on;
  #set_real_ip_from 10.0.0.5;
  location @df_login_limited {
    default_type application/json;
    add_header Retry-After 1 always;
    return 429 '{"error":{"code":429,"context":null,"message":"Too many sign-in or password requests from this address. Please wait a moment and try again.","status_code":429}}';
  }
```

And inside the `location` block that passes `index.php` to PHP-FPM, so that PHP keeps getting the connecting address:

```nginx
    fastcgi_param REMOTE_ADDR $realip_remote_addr;
    fastcgi_param REMOTE_PORT $realip_remote_port;
```

Servers installed with earlier installers have a `limit_req_zone ... zone=mylimit` line and two `location /api/v2/user/session` and `location /api/v2/system/admin/session` blocks. Remove them when you add these lines, so that session checks and token refreshes on those paths are not limited. Then run `sudo nginx -t && sudo systemctl reload nginx`. The complete site the 8.0 installer writes is in `installers/source/<system>.sh` of the release; the [Web Server](/getting-started/optimizing-dreamfactory/web-server) page shows its main parts.

Behind a reverse proxy, load balancer or CDN, uncomment the `real_ip_header`, `real_ip_recursive` and `set_real_ip_from` lines, with one `set_real_ip_from` line per proxy address or CIDR range, and list the same entries in `DF_LOGIN_TRUSTED_PROXIES`. Both limits then count each client by the last address in `X-Forwarded-For` that is not listed. With Cloudflare, list Cloudflare's published ranges the same way. nginx can read Cloudflare's `CF-Connecting-IP` header instead (`real_ip_header CF-Connecting-IP;`), while DreamFactory's failed sign-in limits read `X-Forwarded-For`, so keep `DF_LOGIN_TRUSTED_PROXIES` set as well.

### Apache and IIS

With Apache or IIS, the failed sign-in limits apply, and the web server adds no request limits of its own. To limit sign-in and password requests per client address there as well:

- Apache: a module such as mod_qos (`QS_LocRequestLimitMatch`, `QS_SrvMaxConnPerIP`) or mod_evasive, or a proxy in front of Apache that limits requests.
- IIS: Dynamic IP Restrictions (the `denyByConcurrentRequests` and `denyByRequestRate` settings of the IP and Domain Restrictions role service).

## Integrations that sign in often

- An application server that signs many users in on their behalf, a test harness, or many users behind one NAT address without a proxy header can reach the per-address limits. Raise the limits for that deployment, or list the proxy in `DF_LOGIN_TRUSTED_PROXIES`.
- An integration that sends many calls at once with HTTP Basic credentials counts toward the limit of requests at the same time. Sign in once with `user/session` and send the session token, or raise `DF_NGINX_LOGIN_CONN` (installer-built servers: the `limit_conn` line) to the number of calls it sends at once.
- Clients should wait for the number of seconds in `Retry-After` before trying again.

## Troubleshooting

| Symptom | Cause | What to do |
|---|---|---|
| Every user behind a load balancer or proxy gets `429` after a few failed sign-ins | The proxy is not listed, so all users share its address | Set `DF_LOGIN_TRUSTED_PROXIES` (and the nginx `set_real_ip_from` lines on installer-built servers). The DreamFactory log names the setting when this happens. |
| `429` with `Too many sign-in or password requests from this address` | An nginx request limit | Wait one second, or raise `DF_NGINX_LOGIN_*` (Docker) or the site configuration values |
| `429` with `Too many failed attempts. Please try again in N seconds.` | A failed sign-in limit | Wait `N` seconds, or run `php artisan cache:clear` to clear the counters |
| Limits apply per node with several web nodes | Each node has its own cache | Use a shared cache store such as Redis |
| An integration with HTTP Basic credentials gets `429` under load | More than 10 calls in progress at once from one address | Use a session token, or raise `DF_NGINX_LOGIN_CONN` |

## Related

- [Upgrading to DreamFactory 8.0](/upgrades-and-migrations/upgrading-to-dreamfactory-8.0)
- [Rate Limiting](/Security/rate-limiting): API call limits by user, role, service or endpoint
- [Docker Installation](/getting-started/installing-dreamfactory/docker-installation)
- [Web Server](/getting-started/optimizing-dreamfactory/web-server)
