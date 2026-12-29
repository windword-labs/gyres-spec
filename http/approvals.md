# Tool approvals

A frontend uses these routes to show tool calls that are waiting for the owner, to approve or reject them, and to read or change the policy and the remembered grants. Core keeps the decision. Closing the page does not approve, reject or cancel a waiting request, and any client with a key can decide it. A call that is read-only, the `subagent` tool, or one of these actions never appears here: `memory` `read`, `schedule` `list` or `report`, `schedule_manage` `list`, `skill_manage` `list` or `read`, `skill_install` `inspect`, `computer_use` `capture`, `list_apps`, `list_windows` or `wait`. The managed browser does not ask. A call that a grant or the policy already allows runs without a new request. The same operation rejected or denied earlier in that run does not ask again.

A failed request uses the JSON error body: `error` is the message named below.

Request `id` and grant `id` are 32 lowercase hex characters. Timestamps are UTC.

`config.mode` is the attended policy: `ask`, `edit`, `auto` or `allow`. The initial value is `ask`. `config.unattended` is the policy for a call with `unattended` true (a scheduled run), used instead of `mode`: `deny`, `wait`, `auto` or `allow`. The initial value is `deny`. `config.subagent_policy` is the independent approval policy for delegated subagents: `auto` (default), `allow`, or `follow_parent`. `config.allow_quick_bypass` (boolean, default `true`) controls whether frontends allow switching directly to `allow` (Bypass) from the conversation composer quick picker. `config.auto_reviewer_model` (string, optional, `provider_id/model`) selects the Core provider model used to review gray-zone calls in `auto` mode; when empty or omitted, Core uses the active task's Core model (when non-external) or the conversation's own model at its lowest effort.

- `ask` asks, unless a grant covers the call.
- `edit` does the same, and also allows `write` and `edit` when the target file is inside the conversation's working directory or a workspace root. It does not by itself allow other tools.
- `auto` evaluates each call through three layers: hard redlines (such as `computer_use`, un-presetted write MCP tools, writes outside workspace roots, privilege escalation, remote script pipes, destructive `rm`, force `git push`, `git reset --hard`, `git clean -f`, and sensitive credential paths) always escalate to a pending card; safe deterministic workspace edits and read-only or local dev/test commands pass immediately with `resolver` `auto:rule`; remaining gray-zone calls are reviewed by a lightweight model classifier (`resolver` `auto:classifier`) that returns allow, ask, or deny (failing safe to ask on timeout, error, or after repeated denials in the same run).
- `allow` allows the attended call without asking.
- Unattended `deny` stores the request as `denied` and does not run the call. `reason` is `unattended policy denies operations requiring approval`.
- Unattended `wait` leaves the request `pending` until a client decides it.
- Unattended `auto` runs the same three-layer `auto` evaluation, but any escalation to ask is denied (`status` `denied`, `resolver` `policy:unattended`) instead of waiting for a person.
- Unattended `allow` runs the unattended call without a request.
- Subagent `auto` (default) evaluates a delegated subagent's calls through the three-layer `auto` funnel even when the parent is `ask` or the run is unattended (`unattended: "deny"`), after `once_only`, strict, and host-only checks. Escalations (`ask`) open a pending card attributed to `policy_session` when attended, cleanly deny (`policy:unattended`) when unattended `deny`, or wait when unattended `wait`. External-agent subagents have no native auto-evaluator and fall back safely to the parent card or unattended policy.
- Subagent `allow` permits a delegated subagent's ordinary tools (attended and unattended) without creating cards, while still enforcing `once_only`, strict, host-only, and Bot directory guards.
- Subagent `follow_parent` applies the parent conversation's attended mode or unattended policy unchanged.

A request with `once_only` true is never covered by a mode, a grant or unattended `allow`. An unattended one is denied under every unattended policy, and `reason` is `unattended runs refuse operations only a person may approve; it would have hit:` followed by a newline and `resource`. This is `exec_command` when it would signal a process Core did not start. Clipboard and recording ask unless a grant covers them; `mode` and unattended `allow` do not. An ordinary app asks unless the owner's app mode already allows it. An app reserved to the Core host never creates a request. A blocked app, or an app outside an allow list, fails without a request. An external agent, a plugin tool, and an MCP tool other than the managed browser follow `ask`, `edit` and `allow` like any other call.

`session_modes` overrides `mode` per conversation, `project_modes` overrides `mode` per Project, and `bot_modes` overrides `mode` per Bot. Resolution order for an attended call is: conversation (`session_modes`) → Project (`project_modes`) or Bot (`bot_modes`) → global (`config.mode`). A missing entry inherits the next layer. A request with `policy_session` uses the mode of that parent conversation instead of its own. A child conversation's own entry cannot be set. Interactive mode overrides never escalate an unattended run.

A grant with `scope` `global` omits `session_id` and applies in every conversation. A grant with `scope` `session` includes `session_id` and applies to that conversation and to a request whose `policy_session` is that same id. `tool_wide` true matches the same `tool` and the same `tool_identity` (both empty still matches) and does not depend on `resource`. Otherwise the grant matches the same `tool` and the same `key` only. Grants are also created outside a card, for example a global tool grant made on the Core host; they appear in this list and are revoked here. `key` is an opaque match string, not a credential. Request objects do not include it.

`status` on a request is `pending`, `approved`, `rejected`, `denied`, `expired` or `cancelled`. `scope` on an approved request is `once`, `session` or `global`. `finished_at` is set once the request leaves `pending`. A restart stores a still-waiting request as `expired` with `reason` `Core restarted; this operation was not replayed`.

A key sees and decides only the requests of its own user's conversations, the conversation grants and modes of those conversations, the policy and the global grants. Deciding another user's request answers as for a request that does not exist. Only the first user may choose `global`, change the settings or revoke grants (`403` otherwise).

Changes publish `approvals.changed` on `GET /v1/events`, with no conversation id. One request can publish it more than once. Refetch `GET /v1/approvals`. Submitting a policy or a mode that is already stored publishes nothing.

### Directory requests

A Bot whose directory access is limited to an allowlist (see [Bots](bot.md)) does not simply fail a file or shell call on a path outside it when the call runs in an attended turn of the first user's conversation: the call waits on a request with `dir_policy` set. Approving it adds `dir_policy.allow_path` to that Bot's `allow_paths` (the Bot's profile changes as if it were saved with `PUT /v1/bots/{id}`; a directory whose name contains `*`, `?` or `[` is stored with each such character written as a one-character class such as `[*]`, so the entry matches that directory only), then the call runs if the policy now lets it through. Rejecting it fails the call with the same tool result as a refusal (below). Only the first user may approve one; offer "allow this directory" and "not this time", or only the link to the Bot's settings for any other user. Such a request is `once_only` true, no grant or mode covers it, and a rejected directory does not ask again in that run.

A denylist hit, a Bot with no local directory access, an unattended run, a turn a chat channel (Feishu, Discord) or a peer started, and another user's conversation never wait: the call fails at once. Its tool result (`tool_end` and the stored transcript) has `is_error` true, the refusal text in `content`, and `details.dir_policy`:

```json
{"kind": "not_in_allowlist", "path": "/work/other/notes.txt", "bot_id": "bot-0123456789abcdef", "allow_path": "/work/other"}
```

- `kind` is `not_in_allowlist`, `denied` (a `deny_paths` rule matched) or `none` (the Bot reads no local directories).
- `path` is the absolute path the policy compared (symbolic links resolved).
- `rule` is the matching `deny_paths` rule; only with `denied`.
- `bot_id` is the Bot whose policy refused the call.
- `allow_path` is the directory approving would add: `path` itself when it is a directory, else the directory holding it. Only with `not_in_allowlist`.

A request's `dir_policy` has the same fields (always `not_in_allowlist`). Its `resource` names the directory too, so a client that does not know `dir_policy` still shows what approving does. A `denied` or `none` refusal can only be changed in the Bot's directory settings.

### Device directory protection

Device-level directory protection applies across every conversation on Core (plain chats, Project chats, Bots, subagents, scheduled runs, channels, and external agents). It runs before Bot directory policies, remembered grants, and approval modes (including `allow`). It never opens an approval card or offers an inline bypass: blocked calls fail at once, and only the first user can change rules via `PUT /v1/protected-paths`.

Each rule has a `level` of `no_access` (blocks reads, writes, and shell access; parent-directory traversal in `glob`, `grep`, and workspace file search silently skips matching directories and files) or `read_only` (allows reads and read-only inspection commands, blocks writes, edits, and mutating shell commands). When multiple enabled rules match a path, `no_access` wins over `read_only`. Core also enforces an immutable `no_access` floor on its own credential files (`system_paths`).

A blocked tool result (`tool_end` and the stored transcript) has `is_error` true, the refusal text in `content`, and `details.protected_path`:

```json
{"path": "/home/alice/.ssh/id_ed25519", "rule": "~/.ssh", "level": "no_access"}
```

- `path` is the canonical absolute path compared against the rules (symbolic links resolved).
- `rule` is the matching rule pattern (or system path).
- `level` is `no_access` or `read_only`.

### GET /v1/approvals

Auth: any key
Effect: Returns the policy, the per-conversation modes, every grant, the waiting requests, and one page of decision history.

Query: `session_id` (string, optional) keeps only requests whose `session_id` equals this conversation. It does not filter `pending`, `pending_requests`, grants or `session_modes`. An empty value does not filter. `offset` (int, optional) is the start of the history page. A missing value, or a value that is not an integer, counts as 0. A negative value counts as 0. A value past the filtered history counts as the end of it. The page holds at most 100 requests. There is no page-size parameter.

Request: no body.

Response: `200`

```json
{
  "next_offset": 1,
  "pending": 1,
  "pending_requests": [
    {
      "tool_wide": true,
      "id": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
      "session_id": "2026-10-14T12-00-00_01234567-89ab-cdef-0123-456789abcdef",
      "run_id": "0123456789abcdef0123456789abcdef",
      "tool_call_id": "call_01",
      "tool": "exec_command",
      "resource": "{\"command\":\"printf hello\"}",
      "input": {"command": "printf hello"},
      "cwd": "/work/demo",
      "unattended": false,
      "status": "pending",
      "created_at": "2026-10-14T12:00:00Z"
    }
  ],
  "requests": [
    {
      "tool_wide": true,
      "id": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
      "session_id": "2026-10-14T12-00-00_01234567-89ab-cdef-0123-456789abcdef",
      "run_id": "0123456789abcdef0123456789abcdef",
      "tool_call_id": "call_01",
      "tool": "exec_command",
      "resource": "{\"command\":\"printf hello\"}",
      "input": {"command": "printf hello"},
      "cwd": "/work/demo",
      "unattended": false,
      "status": "pending",
      "created_at": "2026-10-14T12:00:00Z"
    }
  ],
  "state": {
    "config": {"mode": "ask", "unattended": "deny", "subagent_policy": "auto", "allow_quick_bypass": true},
    "grants": [
      {
        "tool_wide": true,
        "cwd": "/work/demo",
        "id": "fedcba9876543210fedcba9876543210",
        "key": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
        "tool": "exec_command",
        "resource": "{\"command\":\"printf hello\"}",
        "scope": "session",
        "session_id": "2026-10-14T12-00-00_01234567-89ab-cdef-0123-456789abcdef",
        "created_at": "2026-10-14T12:00:00Z"
      }
    ],
    "session_modes": {
      "2026-10-14T12-00-00_01234567-89ab-cdef-0123-456789abcdef": "edit"
    },
    "project_modes": {},
    "bot_modes": {}
  },
  "total": 1
}
```

- `state.config` is the policy above. `state.grants` is every grant, in stored order, or `[]`. `state.session_modes`, `state.project_modes`, and `state.bot_modes` map a conversation, Project, or Bot id to `ask`, `edit`, `auto` or `allow`, or `{}`. Non-first users receive empty maps for `project_modes` and `bot_modes`.
- `requests` is the history page, newest `created_at` first, every `status`, after the `session_id` filter. `total` is the filtered count before paging. `next_offset` is the index just after this page; it equals `total` when this page reaches the end.
- `pending` is the number of requests with `status` `pending`, across every conversation. `pending_requests` is those requests, newest first, not paged and not filtered. A waiting request is also in `requests` when the filter and the page include it.
- Request fields that are present when set: `tool_identity` (string), `tool_wide` (true), `policy_session` (parent conversation id), `tool_label` (text to show), `once_only` (true), `peer_id` (triggering peer Core instance id), `peer_name` (peer display name), `peer_grantable` (true only when forced by peer provenance and not a hard once-only guard such as the process guard), `dir_policy` (a [directory request](#directory-requests)), `scope`, `reason`, `resolver`, `finished_at`. They are omitted when empty. `unattended` false is still present. When `auto` mode escalates a call to a `pending` card, `reason` holds the redline or auto-reviewer rationale until the request is decided (at which point `reason` reflects the final decision).
- `tool` is the tool name. For an external agent it is `codex`, `grok`, `pi` or `claude`. `tool_identity` is then `agent:<agent>`, or `agent:<agent>:<operation>` when the grant covers one operation type; `tool_label` is the agent name, or that name, ` · `, and a short operation phrase. A plugin tool uses a `plugin:` identity. `tool_label` is otherwise a short label such as `exec_command · process guard` or `Computer use / ` plus the app name.
- `resource` is the text to show for the target. For `write` and `edit` it is the absolute file path. Otherwise it is a description of the call, often the arguments as JSON text. `input` is the tool arguments as a JSON value. `cwd` is the working directory. `run_id` identifies the run that asked. `tool_call_id` identifies the call inside that run.
- `resolver` is set when this route did not make the decision. It is `hook:` plus a handler id when a hook allowed that one call, `peer_grant:` plus a peer instance id when an active temporary peer allowance approved it, `panel:` plus a plugin id when a plugin panel did, `auto:rule` when `auto` mode's deterministic safe rules approved it, or `auto:classifier` when `auto` mode's reviewer model approved it; those approved records have `scope` `once`. It is `auto:classifier` on a `denied` record blocked by the reviewer model, or `policy:unattended` on a `denied` record that the unattended policy refused (including a once-only request or an `auto` escalation in an unattended run).
- On a grant, `tool_identity`, `tool_wide` and `tool_label` are omitted when empty, and `session_id` is omitted when the scope is `global`. `cwd` and `key` may be empty strings. `created_at` is when the grant was stored.

Errors:

- `503` approvals are not running
- `503` `approval storage unavailable: ` followed by the storage error

Events: none.

### PUT /v1/approval-settings

Auth: any key
Effect: Replaces the global attended mode and the unattended policy. Grants and per-conversation modes stay. When the stored policy actually changes, every waiting request expires and is not run under the new policy; `reason` is `approval policy changed; retry the operation`. Sending the policy that is already stored changes nothing and expires nothing.

Request:

```json
{"mode": "ask", "unattended": "deny", "subagent_policy": "auto", "allow_quick_bypass": true, "auto_reviewer_model": ""}
```

- `mode` (string, required) is `ask`, `edit`, `auto` or `allow`.
- `unattended` (string, required) is `deny`, `wait`, `auto` or `allow`.
- `subagent_policy` (string, optional) is `auto` (default), `allow`, or `follow_parent`. When omitted, the stored value is preserved. Invalid values are refused with `409` `invalid approval mode`. Changing `subagent_policy` expires waiting requests like `mode` and `unattended`.
- `allow_quick_bypass` (boolean, optional): when omitted, the stored value is preserved (default `true`). Changing `allow_quick_bypass` alone saves without expiring waiting requests.
- `auto_reviewer_model` (string, optional): `provider_id/model` for `auto` mode's gray-zone classifier, or `""` to use the conversation's own model at its lowest effort. When omitted, the stored value is preserved. Changing `auto_reviewer_model` alone saves without expiring waiting requests.
- `mode` and `unattended` are replaced together. Omitting either one, or any other value, is refused. Unknown fields are ignored. The body is one JSON object of at most 4096 bytes.

Response: `200`

```json
{"ok": true}
```

Errors:

- `400` invalid settings (the body is not a JSON object of at most 4096 bytes)
- `409` invalid approval mode
- `409` the approval store has faulted; the message is the storage error. If waiting requests were being expired, the new policy may already be stored
- `503` approvals are not running

`400` and `409` `invalid approval mode` do not publish the event. A saved policy publishes once, and each request it expires publishes once more.

Events: `approvals.changed`

### PUT /v1/sessions/{id}/approval-mode

Auth: any key
Effect: Sets or clears this conversation's override of the attended mode. The global policy and grants stay. When the stored override actually changes, waiting requests for this conversation, and waiting requests whose `policy_session` is this conversation, expire and are not run under the new mode. `reason` is `conversation approval mode changed; retry the operation`. Sending the mode already stored, or clearing an override that is already absent, changes nothing and expires nothing.

Path: `id` conversation id.

Request:

```json
{"mode": "allow"}
```

- `mode` (string) is `ask`, `edit`, `auto` or `allow`. An empty string, or a body whose `mode` is absent, removes the override so the conversation inherits `config.mode`.
- Any other value is refused. Unknown fields are ignored. The body is one JSON object of at most 4096 bytes.

Response: `200`

```json
{"ok": true}
```

Errors:

- `404` conversation not found
- `409` the conversation is a child of another conversation; change the parent. The message is `子任务权限跟随父对话，请在父对话调整`
- `400` invalid mode (the body is not a JSON object of at most 4096 bytes)
- `409` invalid approval mode
- `409` the approval store has faulted; the message is the storage error. If waiting requests were being expired, the new mode may already be stored
- `503` approvals are not running

The conversation is checked before the body, so a bad body on a missing conversation is `404`, and on a child conversation is `409`. Those, and `409` `invalid approval mode`, do not publish the event. A saved mode publishes once, and each request it expires publishes once more.

Events: `approvals.changed`

### PUT /v1/projects/{project}/approval-mode

Auth: first user
Effect: Sets or clears a Project's attended approval mode override. Conversations bound to this Project inherit this mode unless they have their own `session_modes` entry. When the stored override actually changes, waiting requests belonging to this Project expire and are not run under the new mode (`reason` is `project approval mode changed; retry the operation`). Sending the already-stored mode changes nothing and expires nothing.

Path: `project` Project id.

Request:

```json
{"mode": "edit"}
```

- `mode` (string) is `ask`, `edit`, `auto` or `allow`. An empty string, or an absent `mode`, removes the override so the Project inherits `config.mode`.
- Any other value is refused. Unknown fields are ignored. The body is one JSON object of at most 4096 bytes.

Response: `200`

```json
{"ok": true}
```

Errors:

- `403` only the first user of this Core can use this
- `404` project not found
- `400` invalid mode
- `409` invalid approval mode
- `409` the approval store has faulted
- `503` approvals are not running

Events: `approvals.changed`

### PUT /v1/bots/{id}/approval-mode

Auth: first user
Effect: Sets or clears a Bot's attended approval mode override. Interactive chats belonging to this Bot inherit this mode unless they have their own `session_modes` entry. The Bot's directory access policy and disabled tool classes still apply regardless of approval mode. When the stored override actually changes, waiting requests belonging to this Bot expire and are not run under the new mode (`reason` is `bot approval mode changed; retry the operation`). Sending the already-stored mode changes nothing and expires nothing.

Path: `id` Bot id.

Request:

```json
{"mode": "edit"}
```

- `mode` (string) is `ask`, `edit`, `auto` or `allow`. An empty string, or an absent `mode`, removes the override so the Bot inherits `config.mode`.
- Any other value is refused. Unknown fields are ignored. The body is one JSON object of at most 4096 bytes.

Response: `200`

```json
{"ok": true}
```

Errors:

- `403` only the first user of this Core can use this
- `404` bot not found
- `400` invalid mode
- `409` invalid approval mode
- `409` the approval store has faulted
- `503` approvals are not running

Events: `approvals.changed`

### POST /v1/approvals/{approval}/decision

Auth: any key; the Tasks board's [plugin page](runs.md#tasks-for-plugin-pages) hook token (`once` or `reject` only, for an approval belonging to a live task's attempt)
Effect: Decides one waiting request. `once` and `reject` affect that request only. `session` and `global` store one grant and also decide every other waiting request that grant covers. An approved call then continues; this response does not include the tool result. A rejected call does not run. `reason` on a rejection is `rejected by user`.

Path: `approval` request `id`.

Request:

```json
{"scope": "once", "peer_grant": "15m"}
```

- `scope` (string, required) is `once`, `session`, `global` or `reject`.
- `peer_grant` (string, optional): `15m`, `30m`, `2h` or `turn`. Accepted only from the first user (never hook tokens) when approving a pending request whose `peer_grantable` is `true` and whose peer is still paired. Grants an in-memory temporary peer allowance for that peer, releases this call and any other pending `peer_grantable` calls for the same peer (and same session for `turn`), and never covers hard once-only guards such as the process guard. Revoked via `DELETE /v1/peers/{peer}/grant`.
- `once` records `approved` with `scope` `once` and stores no grant.
- `reject` records `rejected`, stores no grant, and leaves every other waiting request alone.
- `session` stores a grant with `scope` `session` and `session_id` equal to the request's `session_id` (the child conversation, when the card is the child's). `global` stores a grant with `scope` `global` and no `session_id`. Each matching waiting request is `approved` with that same `scope`. One whose run is already cancelled is `cancelled`, with `reason` `context canceled` or `context deadline exceeded`. One whose check fails is `expired`, with `reason` the check. Those outcomes still record that `scope`. A tool-wide grant replaces grants of that same tool, in the same scope and the same `session_id`, that it covers. A grant that is not tool-wide replaces only a non-tool-wide grant of the same tool and the same `key` in that scope.
- `once_only` true ignores `session` and `global`: the request is approved `once`, and no grant is stored. Offer `once` and `reject` for that card (plus the temporary peer allowance control when `peer_grantable` is true).
- A [directory request](#directory-requests) approved by the first user (any `scope` other than `reject`) first adds its `dir_policy.allow_path` to the Bot's `allow_paths`. If the decision then fails, the entry is removed again, unless it was there before or another approved or pending directory request relies on it.
- A missing or unknown `scope` is refused. Unknown fields are ignored. The body is one JSON object of at most 4096 bytes.

Response: `200`

```json
{"ok": true}
```

- The decided request's `scope` is `once`, `session` or `global` when it was approved, and omitted when it was rejected. `finished_at` is set.

Errors:

- `400` invalid decision (the body is not a JSON object of at most 4096 bytes), invalid `peer_grant`, or `peer_grant` combined with `reject`
- `403` `peer_grant` requested on a non-`peer_grantable` card (such as a process guard card), by a hook token, or by another user
- `403` `only the first user can allow a directory for a Bot`: approving a directory request with another user's key or a hook token
- `400` `a directory request takes no peer grant`
- `409` approving a directory request whose Bot no longer limits its directories to an allowlist, or whose profile cannot be saved; the message says why and the request stays pending
- `409` invalid approval scope
- `409` approval is no longer pending (unknown id, already decided, or already expired)
- `409` peer is no longer paired (when `peer_grant` is set)
- `409` the run was cancelled before the decision. The message is `context canceled`, or `context deadline exceeded` when the run's deadline passed. The record is `cancelled` with `reason` `task cancelled`
- `409` a check failed before the decision. The record is `expired` and `reason` is the same message. The message is whatever check failed, including `working directory changed while waiting for approval`, `file target changed while waiting for approval`, `file appeared while waiting for approval`, `file changed while waiting for approval`, `MCP configuration or tools changed; retry with the current tool list`, or `invalid project cwd "` plus the directory, then `": workspace unavailable; restore the directory or choose another location`
- `409` the approval store has faulted; the message is the storage error. A grant for this decision may already be stored; refetch
- `503` approvals are not running

A `409` that cancels or expires the request still publishes the event. A `409` for a bad scope, a request that is not waiting, or a store fault before anything is saved does not.

Events: `approvals.changed`

### DELETE /v1/approval-grants/{grant}

Auth: any key
Effect: Removes one grant. Every waiting request then expires, not only requests that grant covered, and a call that already started is left running. `reason` is `authorization was revoked; retry the operation`.

Path: `grant` grant `id`.

Request: no body.

Response: `200`

```json
{"ok": true}
```

Errors:

- `409` file does not exist (no grant has this id)
- `409` the approval store has faulted; the message is the storage error. If waiting requests were being expired, the grant may already be gone
- `503` approvals are not running

A missing grant does not publish the event. A removed grant publishes once, and each request it expires publishes once more.

Events: `approvals.changed`

### GET /v1/protected-paths

Auth: any key
Effect: Returns the device-level directory protection rules and Core's immutable self-protection paths. Non-first users receive empty arrays for both fields.

Request: no body.

Response: `200`

```json
{
  "rules": [
    {"id": "builtin:ssh", "path": "~/.ssh", "level": "no_access", "enabled": true, "builtin": true},
    {"id": "builtin:gnupg", "path": "~/.gnupg", "level": "no_access", "enabled": true, "builtin": true},
    {"id": "builtin:aws", "path": "~/.aws", "level": "no_access", "enabled": true, "builtin": true},
    {"id": "builtin:kube", "path": "~/.kube", "level": "no_access", "enabled": true, "builtin": true},
    {"id": "builtin:azure", "path": "~/.azure", "level": "no_access", "enabled": true, "builtin": true},
    {"id": "builtin:gcloud", "path": "~/.config/gcloud", "level": "no_access", "enabled": true, "builtin": true},
    {"id": "rule-0123456789abcdef", "path": "~/Documents/Private", "level": "read_only", "enabled": true, "builtin": false}
  ],
  "system_paths": [
    "/home/alice/.gyres/local-access-key",
    "/home/alice/.gyres/access-keys",
    "/home/alice/.gyres/access-keys.json",
    "/home/alice/.gyres/desktop-ui-token",
    "/home/alice/.gyres/tls/secrets.json",
    "/home/alice/.gyres/plugin-secrets.json"
  ]
}
```

- `rules` holds the built-in credential presets (`builtin` true, always present in fixed order) followed by custom rules (`builtin` false).
- `level` is `no_access` or `read_only`.
- `system_paths` lists Core's own credential files and directories that are always enforced as `no_access` and cannot be disabled.

Errors: none.

Events: none.

### PUT /v1/protected-paths

Auth: first user
Effect: Replaces custom device directory protection rules and updates built-in preset toggles and levels. Built-in presets cannot be deleted or have their `path` changed; any built-in preset omitted from `rules` keeps its currently stored `enabled` and `level`.

Request:

```json
{
  "rules": [
    {"id": "builtin:ssh", "path": "~/.ssh", "level": "no_access", "enabled": true, "builtin": true},
    {"path": "~/Documents/Private", "level": "read_only", "enabled": true}
  ]
}
```

- `rules` (array, required): built-in updates and up to 128 custom rules.
- Each entry requires `level` (`no_access` or `read_only`) and `enabled` (boolean). Custom rules require a non-empty `path` without NUL bytes; an empty `id` is assigned `"rule-"` plus 16 lowercase hex characters. Duplicate custom paths are deduplicated.
- The body is one JSON object of at most 128 KiB.

Response: `200`

Returns the normalized object in the same shape as `GET /v1/protected-paths`.

Errors:

- `400` invalid protected paths payload, empty or NUL-containing path, invalid `level`, or more than 128 custom rules
- `403` only the first user of this Core can use this
- `500` storage write failure

Events: `approvals.changed`
