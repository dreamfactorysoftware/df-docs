---
sidebar_position: 1
title: Role Based Access Control (RBAC)
id: role-based-access
description: "Implement role-based access control in DreamFactory: assign per-service and per-endpoint permissions, create custom roles, and restrict HTTP verbs."
keywords: [RBAC, role-based access, API security, governed API access, permissions, access control, API keys, identity passthrough]
difficulty: "beginner"
---

# Role Based Access Control (RBAC)

## Quick Reference

| Concept | Description |
|---------|-------------|
| **Role** | A named set of permissions that define which services and operations are allowed |
| **Service** | An API endpoint (database, file storage, etc.) |
| **Component** | A specific resource within a service (e.g., `_table/employees`) |
| **Access** | HTTP methods allowed (GET, POST, PUT, PATCH, DELETE) |
| **API Key** | Identifies the app a request comes through. A signed-in user gets the role assigned to them for that app, otherwise the app's default role (see [Roles for each app](#roles-for-each-app)) |

## Permission Hierarchy

```
API Key → Role(s) → Service Access → Component Access → HTTP Methods
```

Roles decide which services, tables and verbs a caller can reach. They do not change the values in the columns a caller is allowed to read. To return masked values for sensitive columns, such as national IDs, emails or diagnosis codes, while the role keeps its access, use [Data Masking](./data-masking/overview.md) (Gold). There, a role can also be given real values for all classes, or for all classes except restricted ones.

## Creating Role Based Access Controls

Over time your DreamFactory instance will likely manage multiple APIs. Chances are you're going to want to silo access to these APIs, creating one or several API keys for each. These API keys will be configured to allow access to one or some APIs, but in all likelihood not all of them. To accomplish this, you'll create a *role* which is associated with one or more services, and then assign that role to an *API Key*.

To create a role, in the left navbar click on the **Role Based Access** tab:

<img src="/img/database-backed-api/role-navbar.png" width="400" alt="Creating a Role for your DreamFactory API" />

Click the purple + button to create a new Role. You are prompted to enter a role name and description. Unlike the service name, the role name is only used for human consumption so be sure to give it a descriptive name such as `MySQL Role`. There is an **Access Overview** section to identify the API(s) which should be associated with this service. The default interface looks like this:

<img src="/img/database-backed-api/role-access-overview.png" width="800" alt="Name your Role" />

The **Service** select box contains all of the APIs you've defined thus far, including a few which are automatically included with each DreamFactory instance (`system`, `api_docs`, etc). Select the `mysql` service. Now here's where things get really interesting. After selecting the `mysql` service, click the **Component** select box. This select box contains a list of all assets exposed through this API! If you leave the **Component** select box set to `*`, then the role has access to all of the APIs assets. However, you're free to restrict the role's access to one or several assets by choosing for example `_table/employees/*`. This would limit this role's access to *just* performing CRUD operations on the `employees` table! Further, using the `Access` select box, you can restrict which methods can be used by the role, selecting only `GET`, only `POST`, or any combination of methods.

If you want to add access to another asset, or even to another service, just click the plus sign next to the **Advanced Filters** header, and an additional row is added to the interface:

<img src="/img/database-backed-api/mysql-role-access.png" width="800" alt="Assign a Service to the Created Role" />

Use the new row to assign another service and/or previously assigned service component to the role. In the screenshot you can see the role has been granted complete access to the `mysql` service's `employees` table, and read-only access to the `departments` table.

Once you are satisfied with the role's configuration, click **Save** to create the role. With that done, it's time to create a new API Key and attach it to this role.

## Example Role

Here is an example of a role that gives GET (read) level access to API Generation & Connections.

<img src="/img/database-backed-api/mysql-example-role.png" width="800" alt="Basic all access role for GETs" />

This role is a good starting point for individuals that will be making API calls using API Docs. Being GET only the Database will not be permanently altered by accident. From here you can change or add additional permissons to fine tune the users permissions in the UI. For instance you could add PATCH or DELETE to the Access column if the user needs those for testing purposes.

## Roles for each app

Every API request carries the key of an app (`X-DreamFactory-API-Key`). In DreamFactory 8.0 and later, a signed-in user's role for a request comes from that app:

1. the role assigned to the user **for that app** (the user's **Roles** list under **Users**), otherwise
2. the app's default role (**Assign a Default Role** on the [API key](/api-generation-and-connections/api-keys)), otherwise
3. no role, and calls to services answer `403`.

A role assigned to a user for one app applies only to that app. System administrators are not affected; they have access through every app. Restricted admins get their access from the **Admins** page.

Signing in does not need a role for the app: `POST /api/v2/user/session` succeeds, and the user's own profile and password endpoints work. Calls to other services answer `403` until the user has a role for the app, or the app has a default role.

DreamFactory 7.x releases gave a user with no role for an app (and no app default role) the role from their earliest role assignment in another app. To keep that during a move to roles per app, see [`DF_APP_ROLE_FALLBACK`](#df_app_role_fallback).

### Who needs a role for which app

| Users | App they need a role for |
|---|---|
| Non-admin users who work in the admin app, including its API Docs tab and AI chat | `admin` |
| Non-admin users who send requests from API Docs | `api_docs` |
| Non-admin users of File Manager | `file_manager` |
| Users who connect an AI client to an [MCP service](/AI/mcp-server) with OAuth sign-in | the MCP service's app, `admin` by default |
| Scheduled tasks that run as a user | the task's app (**Run as app**) |
| AMQP and MQTT subscriptions | the app the subscription was made through |
| Users of your own apps | each app they call, unless the app has a default role |

To assign a role, open **Users**, select the user, and add the app and role to the user's **Roles** list. Through the System API, add a `user_to_app_to_role_by_user_id` record (see [Role Assignment](/system-settings/the-system-api/role-management#role-assignment)). For users who sign in through a sign-in service, use the service's **Role per App** list instead (see [below](#users-who-sign-in-through-a-sign-in-service)). A change takes effect with the user's next request.

### The built-in apps

Every install has the `admin`, `api_docs` and `file_manager` apps, and their keys are the same on every install. Leave these apps without a default role: an app's default role applies to every call made with its key, including calls without a session.

A role assigned to a user for an app applies to every call that user makes with that app's key, from any client that has the key. Assign end users roles for the apps they use, and give the `admin` app roles only to the people who work in the admin app.

### Users who sign in through a sign-in service

Users who sign in through an OAuth, OpenID Connect, Azure AD, LDAP, Active Directory or SAML service get their roles from that service each time they sign in:

- Google, OpenID Connect and Azure AD services replace all of the user's role assignments. Other services replace the assignments for the apps in their **Role per App** list.
- For these users, add each app they use (for example `admin`, `api_docs`, `file_manager`, or a scheduled task's app) to the service's **Role per App** list. A role assigned to them under **Users** can be replaced at their next sign-in.
- A service's default role is given for every app, not only the ones users need. On Google, OpenID Connect and Azure AD services, a default role or a role from group mapping is given for every app, and the **Role per App** list is not used. On other services, the default role is given for every app the list does not name.

### Finding users without a role: `df:app-role-report`

Run the report from the DreamFactory directory, as the user that owns the installation:

```bash
php artisan df:app-role-report
```

It lists each app with its default role and the number of users who have roles for other apps but none for it, followed by the scheduled tasks that run as such a user. Add `--app=<name>` (once or several times) to list those users:

```bash
php artisan df:app-role-report --app=admin --app=api_docs
```

```text
App 'admin', default role (none):
+-------------------------------+------------------+-------------+----------+
| User                          | Sign-in provider | Role in 7.x | Role now |
+-------------------------------+------------------+-------------+----------+
| analyst@example.com           |                  | Reporting   | (none)   |
| jdoe+corp_oidc@example.com    | openid_connect   | Reporting   | (none)   |
+-------------------------------+------------------+-------------+----------+
```

- **Role in 7.x** is the role the user's earliest role assignment gives, which 7.x releases used for this app. **Role now** is the app's default role, or `(none)`.
- **Sign-in provider** shows the type of sign-in service that created the user (for example `google`, `openid_connect`, `azure-ad`, `saml` or `ldap`). When the user's email has a `+<name>` part before the `@`, `<name>` is the service name. Add the app to that service's **Role per App** list.
- The report reads the system database and changes nothing. Run it again after assigning roles: users who have a role for the app are not listed.

AMQP and MQTT subscriptions are not listed. Subscribe again through an app the user has a role for, or assign the user a role for the app used to subscribe.

### When a user has no role for the app

A call from a signed-in user who has no role for the app in use, through an app without a default role, answers `403`:

```json
{
  "error": {
    "code": 403,
    "message": "No role is assigned to user 'analyst@example.com' for app 'api_docs', and the app has no default role. A role assigned to a user for another app applies only to that app. An administrator can assign the user a role for this app under Users (the user's Roles list), or, for users who sign in through a sign-in service, in that service's Role per App list.",
    "status_code": 403
  }
}
```

- For a restricted admin the message says `admin '<email>'` and ends with `An administrator can change this admin's access under Admins.`
- The same message comes back for calls made with HTTP Basic authentication and an API key, and for the calls that scheduled tasks, scripts and AMQP or MQTT subscriptions make to other services.
- Clients should rely on the `403` status, not on the message text.

Where it shows up for administrators:

| Where | What it says |
|---|---|
| DreamFactory log (`storage/logs`), warning | `User id <U> has roles for other apps but none for app '<app>' (id <A>), and the app has no default role, so the request was refused.` It goes on to name `php artisan df:app-role-report --app='<app>'` and `DF_APP_ROLE_FALLBACK`. Logged only for users who have roles for other apps, at most once an hour for each user and app. |
| Admin app | Users without a role for the `admin` app see a notice: `No role is assigned to you for the admin app ('admin'), and the app has no default role, so pages here cannot load data.` It says where an administrator assigns the role. |
| MCP service with **Require Role Access** on | `Forbidden: no access to MCP service '<service>'.` followed by the message above and `The role also needs access to this MCP service.` |
| Scheduled task run history and log | `Scheduled task runs as user '<email>' (id <U>) through app '<app>' (id <A>), but no role is assigned to the user for this app and the app has no default role. Calls that the task's script makes to other services are refused.` For a task without a user: `Scheduled task runs through app '<app>' (id <A>), which has no default role.` |

### `DF_APP_ROLE_FALLBACK`

`DF_APP_ROLE_FALLBACK` (default `false`) is a setting for the move to roles per app. With `true` in `.env`, a user with no role for an app that has no default role gets the role from their earliest role assignment in another app, as in 7.x releases. An app's default role is still used first. The setting applies to calls through every app, including the built-in `admin`, `api_docs` and `file_manager` apps, so while it is on, those users' earliest role applies to every call they make with any app key that gives them no other role. While it is on, such users see neither the `403` message nor the log warning.

Use it only for the time it takes to assign roles:

1. Set `DF_APP_ROLE_FALLBACK=true` in `.env` (Docker: in the container environment), then run `php artisan config:clear`.
2. Run `php artisan df:app-role-report` and assign roles until the apps your users need have no users listed. With the setting on, **Role now** shows the 7.x role with a note that it lasts only while the setting is on.
3. Set `DF_APP_ROLE_FALLBACK=false` (or remove the line), then run `php artisan config:clear`.

## RBAC and SSO Integration

DreamFactory's RBAC system integrates directly with your identity provider (IdP) when users authenticate via SSO (SAML 2.0, OAuth 2.0, LDAP, or Active Directory). This section explains how roles are assigned at login, how to configure attribute-to-role mapping, and how identity passthrough works in the context of RBAC.

### How Roles Are Assigned via SSO

When a user authenticates through an SSO service configured in DreamFactory, the platform evaluates IdP-supplied attributes — such as group membership, department, or job title — and maps them to DreamFactory roles. This mapping is configured per SSO service and happens automatically at login, so users inherit the correct API permissions without any manual role assignment.

The general flow is:

1. User authenticates against your IdP (e.g., Okta, Azure AD, Google Workspace).
2. The IdP sends a SAML assertion or OAuth token containing user attributes (e.g., `memberOf: CN=DataAnalysts,OU=Groups,DC=corp,DC=example,DC=com`).
3. DreamFactory evaluates the Role Mapping rules configured for that SSO service.
4. The matching DreamFactory role(s) are applied to the user's session.
5. An API key bound to those roles controls which endpoints and HTTP methods the user can call.

For details on configuring SSO services, see [SSO & Authentication](/Security/authenticating-your-apis).

### Configuring Attribute-to-Role Mapping

Role mapping is configured per SSO service in the DreamFactory admin panel:

1. Navigate to **Admin > Services** and open your SSO service (e.g., `azure-ad-saml`).
2. Click the **Role Mapping** tab.
3. Add a mapping rule specifying the IdP attribute name, the expected value, and the target DreamFactory role.

**Example configuration** — mapping an Active Directory group to a DreamFactory role:

| IdP Attribute | Attribute Value | DreamFactory Role |
|---|---|---|
| `memberOf` | `CN=DataAnalysts,OU=Groups,DC=corp,DC=example,DC=com` | `Analyst-Read-Only` |
| `memberOf` | `CN=DataEngineers,OU=Groups,DC=corp,DC=example,DC=com` | `Engineer-Full-Access` |
| `department` | `Finance` | `Finance-ReadWrite` |

The `Analyst-Read-Only` role in this example would be configured with GET-only access to the relevant database services, while `Engineer-Full-Access` would permit GET, POST, PUT, PATCH, and DELETE. Users in neither group fall back to the default role configured on the SSO service.

### Identity Passthrough and Database Audit Logs

DreamFactory's identity passthrough feature extends RBAC beyond the API layer into your underlying data source. When a user authenticates via SSO and DreamFactory is configured to pass their identity to the database connection, the database's own audit log records the real user identity — not the generic DreamFactory service account.

**Why this matters for compliance**: In environments subject to HIPAA, SOX, PCI-DSS, or internal audit requirements, database-level audit logs must show which individual accessed or modified data. Without identity passthrough, all database activity appears to come from a single shared service account, which is insufficient for per-user audit trails.

**How it works in practice**:

1. User `alice@corp.example.com` authenticates via SAML SSO.
2. DreamFactory applies the role mapped from Alice's AD group.
3. When Alice's API call reaches the database, DreamFactory sets the database session context to Alice's identity (e.g., via `SET SESSION application_name = 'alice@corp.example.com'` in PostgreSQL, or equivalent in other databases).
4. The database audit log records Alice's identity for that query.

This behavior is configured on the database service connection — contact DreamFactory support or review the [database service documentation](/api-generation-and-connections/api-types/database/generating-a-database-backed-api) for connector-specific configuration options.

## Roles as AAuth scopes

On Gold and Platinum instances with [AAuth](/Security/aauth/overview) turned on, an administrator can offer a role to AI agents as a **scope**. A person who holds the role approves the agent, and the agent's signed requests then run with exactly that role's service access, filters and limits. See [Managing AAuth](/Security/aauth/admin-guide#scopes).
