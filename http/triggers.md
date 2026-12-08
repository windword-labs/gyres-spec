# Event triggers

Event triggers watch external event sources and start unattended agent work when new matching events arrive. Polling triggers run inside Core while Core is running, seed a baseline cursor on creation so existing history does not fire, deduplicate every event durably, and deliver matched batches to a Project conversation, a Bot conversation, the Bot supervisor inbox, or a standalone Task.

Every route below requires an access key belonging to the first user of the Core. Another user's key answers `403`. Every route answers `503` when triggers are not running or when the triggers store is damaged. Successful responses are JSON.

## Trigger object

A trigger is one JSON object. Create and update send the writable fields; responses also include `id`, `created_at`, `updated_at`, and `state`.

- `id` (string): server-assigned identifier (`trg_` followed by 16 lowercase hex characters).
- `name` (string, required): 1 to 100 characters.
- `enabled` (bool, optional, default `true`): disabled triggers stay saved but are not polled.
- `source_type` (string, required): registered adapter type. Currently `github_repo`.
- `source_config` (object, required): adapter-specific configuration.
  - For `github_repo`:
    - `repo` (string, required): `owner/repo` using ASCII letters, digits, `.`, `_`, or `-` (`.` and `..` segments are rejected).
    - `events` (array of strings, required): one or more of `pull_request`, `issue`, `release`, `commit`.
    - `branch` (string, optional): branch name for `commit` polling (up to 200 characters, default branch when omitted).
- `mode` (string, optional, default `poll`): `poll` (or `webhook` for adapters that support push delivery).
- `interval_seconds` (int, optional, default `300`): polling interval in seconds, from `60` through `86400`.
- `cooldown_seconds` (int, optional, default `60`): minimum seconds between automatic deliveries for this trigger, from `0` through `86400`. Manual checks bypass cooldown.
- `target_kind` (string, required): `project`, `bot`, `supervisor`, or `task`.
  - `project`: requires `project_id` of an existing Project. Each delivered batch starts a new ordinary conversation bound to that Project.
  - `bot`: requires `bot_id` of an existing Bot (optional `project_id` binds the conversation to a Project). Each delivered batch starts a new conversation running as that Bot on the Bot's model with the Bot's persona, memory, and tool restrictions.
  - `supervisor`: enqueues each delivered batch into the Bot's background supervisor inbox.
  - `task`: requires `task_id` of an existing standalone Task. Each delivered batch starts a new attempt of that Task (or records a skip if another attempt is running).
- `prompt_template` (string, optional): up to 4000 characters prepended before the untrusted event data block.
- `created_at`, `updated_at` (timestamps, UTC RFC 3339).
- `state` (object, read-only): runtime poll state.
  - `seeded` (bool): true once the initial baseline cursor has been established.
  - `last_poll_at`, `next_poll_at`, `last_event_at`, `last_delivery_at`, `cooldown_until` (timestamps, omitted when empty).
  - `last_error` (string, omitted when empty): last poll or delivery error, scrubbed of secrets.
  - `delivery_count` (int): count of delivered batches.
  - `auth_source` (string, omitted when empty): how credentials were resolved on the last poll (`mcp_oauth`, `mcp_bearer`, `gh_cli`, `env`, or `public`).

### GET /v1/triggers

Auth: any key
Effect: Lists saved triggers (optionally filtered by `project_id`) together with the registered source adapters. Nothing is changed.

Query: `project_id` (string, optional) returns only triggers whose `project_id` matches.

Request: no body.

Response: `200`

```json
{
  "triggers": [
    {
      "id": "trg_0123456789abcdef",
      "name": "Watch PRs",
      "enabled": true,
      "source_type": "github_repo",
      "source_config": {
        "repo": "acme/app",
        "events": ["pull_request", "issue"]
      },
      "mode": "poll",
      "interval_seconds": 120,
      "cooldown_seconds": 60,
      "target_kind": "project",
      "project_id": "3f1a2b4c-5d6e-7890-abcd-ef1234567890",
      "prompt_template": "Triage new PRs and summarize risk.",
      "created_at": "2026-12-01T12:00:00Z",
      "updated_at": "2026-12-01T12:00:00Z",
      "state": {
        "seeded": true,
        "last_poll_at": "2026-12-01T12:02:00Z",
        "next_poll_at": "2026-12-01T12:04:00Z",
        "delivery_count": 0,
        "auth_source": "mcp_oauth"
      }
    }
  ],
  "adapters": [
    {
      "type": "github_repo",
      "event_types": ["pull_request", "issue", "release", "commit"]
    }
  ]
}
```

Errors:

- `403` caller is not the first user.
- `503` triggers are not running or storage is damaged.

Events: none.

### POST /v1/triggers

Auth: any key
Effect: Validates and creates a new trigger, then asynchronously seeds its baseline cursor when enabled in `poll` mode.

Request:

```json
{
  "name": "Watch PRs",
  "enabled": true,
  "source_type": "github_repo",
  "source_config": {
    "repo": "acme/app",
    "events": ["pull_request", "issue"]
  },
  "mode": "poll",
  "interval_seconds": 120,
  "cooldown_seconds": 60,
  "target_kind": "project",
  "project_id": "3f1a2b4c-5d6e-7890-abcd-ef1234567890",
  "prompt_template": "Triage new PRs and summarize risk."
}
```

Response: `201`

Returns the created trigger object.

Errors:

- `400` invalid JSON, invalid source configuration, invalid interval or cooldown, or unknown target (`project_id`, `bot_id`, or `task_id`).
- `403` caller is not the first user.
- `409` maximum number of triggers reached (100).
- `503` triggers are not running or storage is damaged.

Events: `triggers.changed`

### GET /v1/triggers/{id}

Auth: any key
Effect: Returns one trigger and its current runtime state. Nothing is changed.

Request: no body.

Response: `200`

Returns the trigger object.

Errors:

- `403` caller is not the first user.
- `404` trigger not found.
- `503` triggers are not running or storage is damaged.

Events: none.

### PUT /v1/triggers/{id}

Auth: any key
Effect: Updates an existing trigger. When `source_type` or `source_config` changes, Core resets its poll cursor and ETag and re-seeds the baseline asynchronously if enabled in `poll` mode. Omitted fields keep their current values.

Request:

Same shape as `POST /v1/triggers` (partial or full object).

Response: `200`

Returns the updated trigger object.

Errors:

- `400` invalid JSON, invalid source configuration, invalid interval or cooldown, or unknown target.
- `403` caller is not the first user.
- `404` trigger not found.
- `503` triggers are not running or storage is damaged.

Events: `triggers.changed`

### DELETE /v1/triggers/{id}

Auth: any key
Effect: Deletes a trigger, its runtime poll state, and its stored event history. Conversations previously created by the trigger are left intact.

Request: no body.

Response: `200`

```json
{ "deleted": true }
```

Errors:

- `403` caller is not the first user.
- `404` trigger not found.
- `503` triggers are not running or storage is damaged.

Events: `triggers.changed`

### POST /v1/triggers/{id}/check

Auth: any key
Effect: Runs one immediate synchronous poll for the trigger, bypassing cooldown. On an unseeded trigger this establishes the baseline cursor without firing historical items. When new events are found, they are deduplicated and delivered immediately.

Request: empty body or `{}`.

Response: `200`

```json
{
  "trigger": {
    "id": "trg_0123456789abcdef",
    "name": "Watch PRs",
    "enabled": true,
    "source_type": "github_repo",
    "source_config": {
      "repo": "acme/app",
      "events": ["pull_request"]
    },
    "mode": "poll",
    "interval_seconds": 120,
    "cooldown_seconds": 60,
    "target_kind": "project",
    "project_id": "3f1a2b4c-5d6e-7890-abcd-ef1234567890",
    "created_at": "2026-12-01T12:00:00Z",
    "updated_at": "2026-12-01T12:00:00Z",
    "state": {
      "seeded": true,
      "last_poll_at": "2026-12-01T12:05:00Z",
      "next_poll_at": "2026-12-01T12:07:00Z",
      "delivery_count": 1,
      "auth_source": "mcp_oauth"
    }
  },
  "seeded": false,
  "new_events": 1,
  "delivered": true,
  "not_modified": false
}
```

- `seeded` (bool): true when this check established the initial baseline cursor.
- `new_events` (int): count of new non-duplicate events observed in this check.
- `delivered` (bool): true when new events were delivered to the target without error.
- `not_modified` (bool): true when the upstream source returned HTTP `304 Not Modified`.
- `error` (string, omitted when empty): scrubbed poll or delivery error.

Errors:

- `403` caller is not the first user.
- `404` trigger not found.
- `503` triggers are not running or storage is damaged.

Events: `triggers.changed` (and `sessions.changed` / `session.run_started` when a conversation turn starts)

### GET /v1/triggers/{id}/events

Auth: any key
Effect: Returns recent event history for the trigger (newest first, up to 50 records). Nothing is changed.

Request: no body.

Response: `200`

```json
{
  "events": [
    {
      "id": "ev_0123456789abcdef",
      "event_id": "pr:42",
      "event_type": "pull_request",
      "title": "PR #42: Fix cache key",
      "url": "https://github.com/acme/app/pull/42",
      "actor": "alice",
      "summary": "state=open draft=false",
      "occurred_at": "2026-12-01T12:04:00Z",
      "received_at": "2026-12-01T12:05:00Z",
      "status": "delivered",
      "session_id": "2026-12-01T12-05-00_01234567-89ab-cdef-0123-456789abcdef"
    }
  ]
}
```

- `status` is `delivered`, `seeded`, `duplicate`, or `error`.
- `session_id` is present when delivery started a conversation.
- `error` is present only when `status` is `error`.

Errors:

- `403` caller is not the first user.
- `404` trigger not found.
- `503` triggers are not running or storage is damaged.

Events: none.
