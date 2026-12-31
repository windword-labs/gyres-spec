# Models and model settings

These routes are how a client lists models, sets the default model and the provider list, and reads or writes the Core-wide switches that sit next to chat: context mode, pre-prompt text, the fallback chain, recap, recovery, what happens to a message sent while a turn is running, and the owner's memory. Per-conversation model choice is a different set of routes.

JSON responses are `application/json`. An error body is `{"error":"<message>","failure":{"code":"core_request_failed","message":"<message>","http_status":<status>,"details":"<message>"}}`. Every administrator route except `POST /v1/complete` sends `Cache-Control: no-store`.

The Settings default is one provider and that provider's first active model. `GET /v1/chat-defaults` and `PUT /v1/chat-defaults` are a view of that default. A model choice object is:

```json
{ "provider_id": "acme", "model": "demo-model", "reasoning_effort": "", "speed": "" }
```

`reasoning_effort` may be empty (the model's default) or an effort/thinking value supported by that model (such as `none`, `on`, `low`, `medium`, `high`). `speed` is empty on this default (`speed` elsewhere is a service-tier id).

External agents use the provider ids `local-codex`, `local-grok`, `local-pi`, `local-claude`, `local-cursor` and `local-dsh`. They are not providers. The default model, the utility model, the fallback chain and `POST /v1/complete` refuse them.

### GET /v1/chat-defaults

Auth: any key
Effect: Returns the Settings default model, the model a new conversation would use when that default is missing, and the host-wide `question_auto_select` and `reply_language` preferences.

Request: no body.

Response: `200`

```json
{
  "defaults": {
    "provider_id": "acme",
    "model": "demo-model",
    "reasoning_effort": "",
    "speed": ""
  },
  "effective": {
    "provider_id": "acme",
    "model": "demo-model",
    "reasoning_effort": "",
    "speed": ""
  },
  "question_auto_select": true,
  "reply_language": ""
}
```

- `defaults` is the Settings default: the selected provider, or else the first enabled provider that has an active model, and that provider's first active model, along with the saved `reasoning_effort` when supported by that model (otherwise `""`). It is JSON `null` when no enabled provider has an active model. `speed` is always `""`.
- `effective` is the same object when `defaults` is set. When `defaults` is null, it is the first provider row of `GET /v1/models`, with empty `reasoning_effort` and `speed`. When that list has no provider row, `provider_id` is empty and `model` is the configured connection's model, or `""`.
- `question_auto_select` (boolean, default `true`): when `true`, unanswered user questions automatically select the first option after 60 seconds. When `false`, interactive foreground turns wait without a deadline until answered or cancelled, while unattended runs, subagents, chat channels, and autonomous goals still keep the 60-second automatic fallback.
- `reply_language` (string, default `""`): empty means Auto (replies match the language of the user's messages). A non-empty value pins the assistant's reply language across chats (intermediate progress notes and final replies), unless the user explicitly asks for another language in a message.

Errors:

- `500` Core has no home directory

Events: none.

### GET /v1/context-default

Auth: admin
Effect: Returns the default context mode for newly created conversations and the global automatic compaction threshold settings. `window` rotates into a fresh context window with a structured handoff; `summary` keeps a compacted summary plus a recent tail. A conversation that already has its own mode is left as it is. Anything other than `summary` is reported as `window`, including a missing value.

Request: no body.

Response: `200`

```json
{
  "mode": "window",
  "threshold_percent": 80,
  "threshold_max_tokens": 0
}
```

- `mode` is `window` or `summary`.
- `threshold_percent` is an integer from `20` to `80` (default `80`).
- `threshold_max_tokens` is `0` (unlimited) or an integer from `8192` to `10000000`.

Errors:

- `500` the setting could not be read

Events: none.

### GET /v1/fallback-models

Auth: admin
Effect: Returns the global fallback chain. It is off when it has never been saved. While `enabled` is true, a turn whose model Core resolved can move to this chain after that model's own retries are spent and the failure happened before any output. A model named on the turn request stays on that model. Each later entry is tried once, in order, while the new failure is still a reason below. An entry equal to a model already tried on this request is skipped, and so is one that is no longer an active model of an enabled provider. The next request starts again from the conversation's own model.

A failure moves along the chain when it is a rate limit, an HTTP status of 500 or higher, an overload or unavailable service with no status, a timeout before output, a network failure, a missing model, an authentication failure, or an insufficient balance. Context overflow, a bad request, malformed output, a cancel, output that already started, and a failure inside Core stay on the original error.

Request: no body.

Response: `200`

```json
{
  "enabled": false,
  "models": []
}
```

- `enabled` is the switch. `false` still returns any saved `models`.
- `models` is tried in order. Each item is `provider_id` and `model`. The array is empty when nothing is saved, never JSON `null`.

Errors: none.

Events: none.

### GET /v1/memory

Auth: any key
Effect: Returns the owner memory of the caller's user, for any key of that user, ordinary or administrator; no key reaches another user's memory: the snapshot, the review settings, and the review jobs. Each user has their own; a user who has never saved any gets empty texts and the default settings. Review transcripts are cleared before the response is sent. This is the owner memory, not one project's memory: project text is not in `snapshot`.

Request: no body.

Response: `200`

```json
{
  "snapshot": {
    "user": "Prefers short answers.",
    "memory": "The demo service listens on port 15100.",
    "version": "0000000000000000000000000000000000000000000000000000000000000000"
  },
  "state": {
    "generation": 1,
    "config": {
      "enabled": true,
      "review_enabled": true,
      "provider_id": "",
      "model": "",
      "skill_learning": false
    },
    "jobs": [
      {
        "id": "b1c2d3e4f506789012345678",
        "session_id": "2026-10-14T12-02-00_550e8400-e29b-41d4-a716-446655440000",
        "through": "msg_550e8400-e29b-41d4-a716-446655440000",
        "provider_id": "acme",
        "model": "demo-model",
        "project": "",
        "transcript": "",
        "status": "failed",
        "attempts": 3,
        "error": "the model did not answer",
        "next_attempt": "0001-01-01T00:00:00Z",
        "created_at": "2026-10-14T12:00:00Z",
        "generation": 1
      }
    ],
    "counters": {},
    "audit": [],
    "forgotten": []
  },
  "directory": "/data/memories/owner"
}
```

- `snapshot.user` and `snapshot.memory` are the two memory texts. Entries inside a text are separated by a blank line, `---`, and a blank line. `version` is the id of this text; send it back on `PUT /v1/memory`.
- `state.generation` increases when an edit drops queued reviews.
- `config.enabled` turns memory on. `review_enabled` turns the background review and automatic slow-path consolidation on. With no saved state both are true. Background reviews trigger after 3 minutes of conversation inactivity (debounced on every completed turn), before context compaction, when `/new` sets aside a Bot chat, on archive, and (when `skill_learning` is enabled) after 20 accumulated tool calls. Empty `provider_id` and `model` together mean the review uses the global Utility Model when configured and available, otherwise the conversation's model (or the Settings default for external-agent sessions); a saved pair overrides that choice. Optional `consolidate_provider_id` and `consolidate_model` choose a dedicated native model for slow-path consolidation (both empty falls back to the Settings default native model). `skill_learning` adds skill writing to chat and to the review.
- `consolidation` (optional object) maps scope keys (`"global"` and `"project:<id>"`) to `{last_at?, last_attempt?, writes_since, last_error?, last_summary?}` tracking dirty writes and the latest slow-path consolidation run.
- `jobs` is JSON `null` until the first review. `transcript` is always `""` here. `status` is `pending`, `running`, `done`, `failed` or `superseded`. `attempts` counts runs. `error` is present after a failure; a review dropped because the owner edited memory says `Owner changed memory; older review discarded`. `next_attempt` is UTC, or `0001-01-01T00:00:00Z` when unset. `through` is the message the review has read through. `review_provider_id` and `review_model`, when present, are the model a running review was given. At most 50 finished jobs are kept.
- `counters` maps a conversation id to `{count, last_message_id}` and, when skill learning is counting tool calls, `tools`. It is `{}` when empty.
- `audit` is the latest 100 notes, oldest first once the cap is reached. Each note is `{at, action, target, source, detail}`. `action` is `edit`, `add`, `replace`, `remove`, `rollback`, or `review_` plus a job status. A save made through `PUT /v1/memory` records `edit` with `source.origin` `desktop` and `detail` `Owner edited memory`.
- `forgotten` lists up to the 500 newest deduplicated opaque hashes of entries an edit or removal dropped, so a later review does not put the same entry back. JSON `null` until the first one.
- `directory` is the absolute directory of this memory: `<home>/memories/owner` for the first user, `<home>/memories/<user id>` for any other, which exists only after that user's first save.

Errors:

- `500` memory could not be opened or read

Events: none.

### GET /v1/memory/user/history

Auth: any key
Effect: Returns up to 10 rolling full-file snapshots of the caller's user's `user` memory file, newest first. Changes nothing; reading a user who has never written memory leaves no directory behind. The response sends `Cache-Control: no-store`.

Request: no body.

Response: `200`

```json
{
  "entries": [
    {
      "id": "a1b2c3d4e5f6789012345678",
      "at": "2026-10-14T12:02:00Z",
      "origin": "user",
      "reason": "Owner edited memory",
      "version": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
      "content": "Prefers short answers."
    }
  ]
}
```

- `entries` is `[]` when no snapshots have been recorded yet.
- `id` is the snapshot identifier to pass to `POST /v1/memory/user/rollback`.
- `at` is an RFC 3339 UTC timestamp.
- `origin` is `initial` (seeded baseline before the first tracked change when existing text was non-empty), `tool`, `review`, `user`, `consolidate`, or `rollback`.
- `session_id` is included when the write originated from a conversation turn or review.
- `version` is the lowercase hex SHA-256 of `content`, or `""` when `content` is empty.
- `content` is the full file text stored at that snapshot.

Errors:

- `500` memory or history could not be read

Events: none.

### GET /v1/memory/memory/history

Auth: any key
Effect: `GET /v1/memory/user/history` for the caller's user's cross-project `memory` file.

Request: no body.

Response: `200` `{ "entries": [...] }`, same shape as `GET /v1/memory/user/history`.

Errors:

- `500` memory or history could not be read

Events: none.

### POST /v1/memory/user/rollback

Auth: any key
Effect: Restores the caller's user's `user` memory file to a recorded snapshot when `version` still matches the current snapshot. A content-changing rollback records a new `rollback` snapshot (so rollback is reversible), marks dropped entries forgotten, invalidates pending reviews, and returns the updated `GET /v1/memory` view. The response sends `Cache-Control: no-store`.

Request:

```json
{
  "id": "a1b2c3d4e5f6789012345678",
  "version": "0000000000000000000000000000000000000000000000000000000000000000"
}
```

- `id` and `version` are both required and must be non-empty. Unknown fields are rejected.

Response: `200`

The same object as `GET /v1/memory`. Job `transcript` values are `""`.

Errors:

- `400` invalid settings request, or id and version are required
- `404` history snapshot not found
- `409` memory changed; refresh before saving, or the snapshot exceeds 8000 characters
- `500` memory or history could not be read or written

Events: none.

### POST /v1/memory/memory/rollback

Auth: any key
Effect: `POST /v1/memory/user/rollback` for the caller's user's cross-project `memory` file.

Request: as `POST /v1/memory/user/rollback`.

Response: `200`

The same object as `GET /v1/memory`. Job `transcript` values are `""`.

Errors:

- `400` invalid settings request, or id and version are required
- `404` history snapshot not found
- `409` memory changed; refresh before saving, or the snapshot exceeds 8000 characters
- `500` memory or history could not be read or written

Events: none.

### POST /v1/memory/consolidate

Auth: any key
Effect: Runs slow-path consolidation immediately on the caller's user's global memory pair (`user` and `memory` together) to deduplicate entries, resolve contradictions, normalize relative dates, prune expired temporary states, and compact within 8,000 characters per file. If both files are empty, returns a no-op without calling a model. Output is validated against the 8,000-character limit and the AI-write credential guard before writing; when content changes, rolling history snapshots with origin `consolidate` are recorded and pending reviews are invalidated. The response sends `Cache-Control: no-store`.

Request: no body.

Response: `200`

```json
{
  "changed": true,
  "summary": "Merged duplicate editor preferences and normalized dates.",
  "view": { /* same object as GET /v1/memory */ }
}
```

Errors:

- `409` memory changed concurrently while consolidating; retry
- `500` memory could not be opened or read
- `502` consolidation model unavailable, returned invalid output, exceeded character limits, or failed the credential guard

Events: none.

### GET /v1/models

Auth: any key
Effect: Lists every model the chat can send, the model id of the connection Core would call when a request names no provider, and the descriptor metadata of every external agent visible to the caller. Provider rows come from each enabled provider's active list, in saved order. External-agent rows follow, in the order Codex, Grok, pi, Claude, Cursor, dsh, and only for an agent that is switched on, signed in, and whose last check reported no error. An ordinary key does not receive an agent's rows or descriptor unless that agent allows non-administrators. The first time an agent has no saved check, this response waits up to 10 seconds for one; a check older than 10 minutes is refreshed in the background and this response still returns the previous rows. Building `external_agents` reads only saved settings and static descriptors; it never runs CLI detection or account-quota probes.

Request: no body.

Response: `200`

```json
{
  "models": [
    {
      "provider_id": "acme",
      "provider_name": "Acme",
      "provider_host": "192.0.2.20",
      "name": "Demo",
      "model": "demo-model",
      "limits": { "context_window": 128000, "max_output": 8192 },
      "limits_source": "catalog",
      "images_supported": true,
      "image_input": true,
      "reasoning": true,
      "reasoning_levels": ["low", "high"],
      "reasoning_efforts": ["low", "high"],
      "thinking_format": "openai_effort",
      "thinking_mode": "levels",
      "thinking_source": "provider"
    }
  ],
  "current": "demo-model",
  "external_agents": [
    {
      "id": "codex",
      "label": "Codex",
      "provider_id": "local-codex",
      "follow_up_mode": "steer_live",
      "account_mode": "account",
      "has_sandbox": true,
      "capabilities": {
        "steering": true,
        "terminal": true,
        "session_usage": true,
        "account_quota": true,
        "unattended": false
      }
    }
  ]
}
```

- `models` is an array, `[]` when there are none.
- `provider_id` and `model` identify the row. `provider_name` is the provider's name, or its id when the name is empty. For an external agent it is `Codex (local)`, `Grok (local)`, `pi (local)`, `Claude (local)`, `Cursor (local)` or `dsh (local)`. `name` is the display name, or `model` when none was stored.
- `provider_host` is the hostname of the provider's base URL, lowercased, without port, path or credentials. Omitted when the URL has no host. External-agent rows omit it.
- `limits.context_window` and `limits.max_output` are token counts. Either number is omitted when unknown, so `limits` may be `{}`. `limits_source` is `manual` (set on the provider), `provider` (from the last model fetch), `catalog` (a known model id) or `unknown`. External-agent rows send `limits` `{}` and `limits_source` `""`.
- `images_supported` is the owner's image switch for that model. Absent means the owner has not set it. Core enforces this on send: images reach the model only when it is `true`; otherwise each image in the request is replaced by a text placeholder (the conversation keeps the images). `image_input` is that switch when it is set, otherwise what the provider's model list said. `reasoning` and `reasoning_levels` come from that list (or the offline model catalog / manual override for `reasoning`). All three are omitted when unknown.
- `reasoning_efforts` is the effort or thinking values a request may send (for example `["none", "low", "medium", "high"]`, `["none", "on"]`, or `["low", "medium", "high"]`), with `default_reasoning_effort` when an external agent has one. On a provider row, Core resolves `reasoning_efforts`, `thinking_format` (`openai_effort`, `enable_thinking`, `thinking_object`, `anthropic_thinking`, or `none`), `thinking_mode` (`levels`, `toggle`, or `none`), and `thinking_source` (`manual`, `provider`, or `catalog`) across three layers: per-model `model_thinking` override, live `/models` `supported_reasoning_levels`, and the offline catalog plus known provider/endpoint dialects. Unverified custom endpoints with no live levels and no override omit `reasoning_efforts` and `thinking_format` so Core never sends unverified thinking parameters. External-agent rows include `reasoning_efforts` when the agent reported any. Empty fields are omitted.
- Plugin rows (a plugin's [`models_from`](../../docs/plugins.md#models-from-a-resident-process) models, while the plugin is enabled) have `provider_id` `plugin:<plugin name>`, `provider_name` the plugin name, `model` and `name` as the plugin listed them, no `provider_host`, `images_supported` and `image_input` from its `input`, `reasoning`, `reasoning_levels` and `reasoning_efforts` from its listing, and `limits_source` `provider`. They follow the external-agent rows. `plugins.changed` means the plugin rows may have changed.
- `service_tiers` is `[{id, name, description}]` and `default_service_tier` is one of those ids. Only Codex rows carry them, and only when the check reported tiers. `id` is the value to send as `speed` on a conversation.
- Claude rows include `images_supported: true`.
- `current` is a model id, with no provider. It is the configured connection's model when that connection has both a base URL and a model; otherwise the first active model of the first enabled provider; otherwise `""`. Saving providers or the Settings default keeps that connection aligned with the selected provider's first active model.
- `external_agents` is an array (never `null`) of external-agent descriptors visible to the caller in canonical listing order (`codex`, `grok`, `pi`, `claude`, `cursor`, `dsh`), or `[]` for a hook token. Administrators receive every registered agent (including disabled agents, so clients can label existing conversations and inspect capabilities); non-administrator keys receive only agents whose `allow_members` setting is true. Each entry carries `id`, `label`, `provider_id`, `follow_up_mode` (`steer_live`, `steer_boundary`, `interject` or `queue`), `account_mode` (`account` or `providers`), `has_sandbox` (boolean) and `capabilities` (`steering`, `terminal`, `session_usage`, `account_quota`, `unattended`).

Errors:

- `500` provider settings could not be read

Events: none.

### GET /v1/pre-prompt

Auth: admin
Effect: Returns the optional text added to the system instructions of a model request. A non-empty model entry wins over that provider's entry, which wins over `global`. An empty string does not win. The next request uses whatever is saved at that moment. The text is an instruction, and it is not written into the conversation.

Request: no body.

Response: `200`

```json
{
  "global": "Answer in English.",
  "providers": { "acme": "Prefer metric units." },
  "models": { "acme": { "demo-model": "Keep the answer under four sentences." } }
}
```

- `global` is omitted when empty.
- `providers` maps a provider id to text. `models` maps a provider id to a map of model id to text. Both are `{}` when unset, never JSON `null`.

Errors:

- `500` the setting could not be read

Events: none.

### GET /v1/provider-settings

Auth: admin
Effect: Returns the provider list, which provider is selected, and the revision a later save must send back. API keys are never returned on this route: `has_key` says whether one is stored, and an administrator can reveal a stored key on demand through `POST /v1/provider-settings/{id}/reveal-key`. Send the whole document back on `PUT /v1/provider-settings`; fields left out are deleted, except a stored key, which stays unless the save replaces or clears it.

Request: no body.

Response: `200`

```json
{
  "providers": [
    {
      "id": "acme",
      "catalog_id": "acme",
      "name": "Acme",
      "protocol": "openai",
      "api_format": "chat_completions",
      "enabled": true,
      "base_url": "https://192.0.2.20/v1",
      "has_key": true,
      "available": ["demo-model", "demo-small"],
      "active": ["demo-model"],
      "model_names": { "demo-model": "Demo" },
      "model_images": { "demo-model": true },
      "image_transport": "inline",
      "model_limits": { "demo-model": { "context_window": 128000, "max_output": 8192 } },
      "detected_models": {
        "demo-model": { "name": "Demo", "vendor": "acme", "image_input": true, "reasoning": true, "reasoning_levels": ["low", "high"] }
      }
    }
  ],
  "selected_id": "acme",
  "revision": "0000000000000000000000000000000000000000000000000000000000000000"
}
```

- `providers` is `[]` when none are saved. `selected_id` is `""` when none is selected. The Settings default is the selected provider's first `active` model, or the first enabled provider that has one.
- `id` is unique and must not be `local-codex`. `name` is the label. `catalog_id`, when set, picks a known limit table. `custom` is present only when it is true, for a provider the owner added by URL.
- `protocol` is what `POST /v1/provider-settings/fetch` calls. `api_format` is `chat_completions` or `responses`, and is omitted when unset. Unset means chat completions.
- `enabled` with an empty `base_url` is refused on save. `base_url` is an `http` or `https` URL with a host and with no user name, password, query or fragment.
- `api_key` is never in a response. `has_key` is true when a key is stored for the provider. `available` is the last fetched id list. `active` is the models chat may use, in order; the first entry is that provider's contribution to the Settings default. Either list is JSON `null` when missing. Empty maps are omitted.
- `model_names` maps a model id to a display name. `model_images` maps a model id to whether the owner allows images. `model_thinking` maps a model id to a thinking wire protocol override: `none`, `openai_effort`, `enable_thinking`, `thinking_object`, or `anthropic_thinking` (omitted or `""` means auto-detect). `image_transport` is `inline` or `files`, and is omitted when unset. `files` is allowed only with `api_format` `responses`.
- `model_limits` maps a model id to `{context_window, max_output}`. A saved limit must have `context_window` from 4096 to 10000000 and `max_output` from 0 to 10000000. `detected_model_limits` and `detected_models` are what the last fetch reported. `detected_models` values use `name`, `vendor`, `image_input`, `reasoning` and `reasoning_levels`, each omitted when the fetch did not say.
- `revision` is 64 hexadecimal characters. It changes when the providers change, and when the connection copied from the selected provider changes. `PUT` must send the value from this response.

Errors:

- `500` provider settings could not be read

Events: none.

### GET /v1/recap-settings

Auth: any key
Effect: Reports whether conversation recaps are active. Recaps are active only when the recap switch is on and the recap plugin can run. While it is off, no recap is written and a conversation's recap reads as empty.

Request: no body.

Response: `200`

```json
{ "enabled": true }
```

Errors: none.

Events: none.

### GET /v1/recovery-settings

Auth: any key
Effect: Returns whether interrupted work continues on its own after Core starts. The default is on.

Request: no body.

Response: `200`

```json
{ "auto_resume": true }
```

- `auto_resume` true continues an interrupted turn after restart. False leaves it waiting.

Errors:

- `503` recovery is not running

Events: none.

### GET /v1/running-input-settings

Auth: any key
Effect: Returns what a follow-up message does while a turn is running. `steer` folds it into the running turn. `queue` holds it until that turn finishes. `interrupt` interrupts the active step (or external-agent turn) and delivers the new message next without ending the run. A missing setting means `steer`.

Request: no body.

Response: `200`

```json
{ "mode": "steer" }
```

- `mode` is `steer`, `queue`, or `interrupt`.

Errors:

- `500` the stored mode is not one of `steer`, `queue`, or `interrupt`, or the setting could not be read

Events: none.

### GET /v1/utility-model

Auth: any key
Effect: Returns the optional global Utility Model used by lightweight background tasks (memory observer reviews, auto-approval classification, auto-effort classification, conversation recaps, incident summary preparation, and `POST /v1/complete` requests with `model_tier: "utility"`). The setting is explicit-only: Core never auto-picks a model when unset.

Request: no body.

Response: `200`

```json
{
  "provider_id": "acme",
  "model": "demo-small",
  "configured": true,
  "available": true
}
```

- `provider_id` and `model` are the saved pair, or both `""` when unset.
- `configured` is `true` when both `provider_id` and `model` are saved.
- `available` is `true` when `configured` is `true` and the saved pair currently resolves to an active model of an enabled provider. When `configured` is `true` and `available` is `false`, lightweight callers fall back to the conversation or Settings default model until the provider/model is restored or changed.

Errors:

- `500` Core has no home directory, or the setting could not be read

Events: none.

### POST /v1/complete

Auth: admin
Effect: Runs one model turn for an existing conversation and returns the whole reply as text. There are no tools and no stream. The call is limited to 90 seconds and is recorded on that conversation's usage. When `provider_id` and `model` are omitted and `model_tier` is `"utility"`, Core uses the configured global Utility Model when available and falls back to the conversation's Core-callable model (applying the model's lowest verified reasoning effort when `reasoning_effort` is omitted). Otherwise the model is the one Core would call for the conversation (an external-agent conversation uses the Settings default when that default is a usable provider model). Explicit `provider_id`, `model` and `reasoning_effort` replace that choice when non-empty. When `fork_prompt` is non-empty and the resolved provider+model matches the conversation's last completed native turn within the hot-cache window (5 minutes) with sufficient compaction headroom, Core runs a read-only tail-append fork over the session's cached prefix with tool execution disabled (falling back automatically to the standalone `system` and `messages` payload if ineligible or if the fork attempt fails).

Request:

```json
{
  "session_id": "2026-10-14T12-02-00_550e8400-e29b-41d4-a716-446655440000",
  "purpose": "summarize",
  "system": "Answer in one sentence.",
  "max_tokens": 1024,
  "model_tier": "utility",
  "fork_prompt": "Summarize the conversation above in one sentence. Do not use tools.",
  "messages": [
    { "role": "user", "text": "Where did the work stop?" }
  ]
}
```

- `session_id` is required. It is an existing conversation id.
- `purpose` is required. It is 1 to 32 characters: a lowercase letter, then lowercase letters, digits or underscores. It must not be `chat`, `compaction`, `memory_review` or `recap`.
- `system` is optional. `messages` is required. Each item is `role` (`user`, `assistant` or `system`) and `text`. `system` roles are appended to `system`, separated by a blank line. The last `user` or `assistant` item must be `user`, and there must be one.
- `max_tokens` defaults to 1024 when omitted or 0, and cannot be above 4096.
- `model_tier` is optional: `""` (default) or `"utility"`. Ignored when `provider_id` or `model` is explicitly passed.
- `fork_prompt` is optional: a concise user-role tail instruction used when Core can reuse the session's hot native prompt-cache prefix read-only without mutating conversation history. `system` and `messages` remain required as the standalone fallback payload.
- `provider_id` and `model` optionally name an active model of an enabled provider. `reasoning_effort` optionally names a reasoning effort supported by that model. Unknown fields are rejected. The body is at most 1 MiB.

Response: `200`

```json
{
  "text": "The work stopped after the settings page.",
  "provider_id": "acme",
  "model": "demo-model",
  "usage": {
    "input_tokens": 120,
    "output_tokens": 18,
    "cache_read_tokens": 0,
    "cache_write_tokens": 0
  }
}
```

- `text` is the reply's text, pieces joined by newlines. It may be `""`. A reply cut off at the output limit is an error, not a short `text`.
- `provider_id` and `model` are the model that answered.
- `usage` counts tokens. `cache_usage_reported` is present only when true.

Errors:

- `400` invalid json
- `400` session_id is required: usage is recorded on a conversation
- `400` purpose must match `^[a-z][a-z0-9_]{0,31}$` and not be one of Core's (`chat`, `compaction`, `memory_review`, `recap`)
- `400` max_tokens is at most 4096
- `400` model_tier must be empty or "utility"
- `400` message role must be user, assistant or system
- `400` messages must end with a user message
- `400` `model <provider_id>/<model>: <reason>` when that model is an external agent, is not an active model of an enabled provider, names an unsupported reasoning effort, or has a base URL or API format Core cannot call
- `404` session not found
- `409` no model Core can call for this conversation: set a Settings default model or pass provider_id and model
- `429` too many completions are already running (at most 4 at once)
- `499` request ended
- `502` the model failed, the request was aborted, or the reply was cut off at the output token limit
- `503` storage unavailable; reconnect and retry
- `503` Core is moving its data directory; try again when it finishes
- `504` the model did not answer in time

Events: none.

### POST /v1/memory/jobs/{id}/retry

Auth: any key
Effect: Queues a failed memory review of the caller's user again. Attempts and the error are cleared, and the next try is not delayed. Any other status, and another user's job, is refused. Refetch `GET /v1/memory` to see the job.

Path: `id` review job id from `state.jobs`.

Request: no body.

Response: `200`

```json
{ "ok": true }
```

Errors:

- `409` failed review not found, or memory could not be opened

Events: none.

### POST /v1/provider-settings/fetch

Auth: admin
Effect: Asks a provider for its model list and returns the ids, display names, limits and the extra facts the list reported. Nothing is saved. The client copies what it wants to keep into `PUT /v1/provider-settings`.

Request:

```json
{
  "provider_id": "acme",
  "protocol": "openai",
  "base_url": "https://192.0.2.20/v1",
  "api_key": "example-key"
}
```

- All four fields may be empty. A known `provider_id` fills each empty field from the saved provider. Without `provider_id`, an empty `api_key` uses the key of a saved provider whose `base_url` (and `protocol`, when sent) is exactly the one sent, so a client that never sees keys can fetch for a saved provider. An unknown `provider_id` with an empty `base_url` is refused. A `base_url` on the request is used as sent.
- `protocol` defaults to `openai`. `anthropic`, `google`, `custom` and `ollama` are recognised. Any other value is called as an OpenAI-compatible list. `custom` tries `{base}/models`, then `{base}/v1/models` when the base path does not already end in a version segment such as `v1`. `ollama` sends no key. The call gives up after 20 seconds.
- Unknown fields are ignored.

Response: `200`

```json
{
  "models": [
    {
      "id": "demo-model",
      "name": "Demo",
      "limits": { "context_window": 128000, "max_output": 8192 }
    }
  ],
  "detected_models": {
    "demo-model": {
      "name": "Demo",
      "vendor": "acme",
      "image_input": true,
      "reasoning": true,
      "reasoning_levels": ["low", "high"],
      "reasoning_efforts": ["low", "high"],
      "thinking_format": "openai_effort",
      "thinking_mode": "levels",
      "thinking_source": "provider"
    }
  }
}
```

- `models` is `[]` when the provider lists none. `name` falls back to `id`. `limits` is omitted when `context_window` is outside 4096–10000000 or `max_output` is outside 0–10000000.
- `detected_models` is always an object, `{}` when the list said nothing beyond ids. A key is a model id. `name` is omitted when it equals the id. `vendor`, `image_input`, `reasoning` and `reasoning_levels` are omitted when the list did not say. `image_input` and `reasoning` are booleans, not display text.

Errors:

- `400` invalid json
- `400` unknown provider
- `500` saved provider settings could not be read
- `502` the provider list could not be fetched or parsed, including a missing base URL

Events: none.

### PUT /v1/chat-defaults

Auth: admin
Effect: Updates the Settings default model, the host-wide `question_auto_select` preference, the host-wide `reply_language` preference, or any combination. When a model is supplied, that provider becomes the selected provider and the model becomes its first active model; other providers are unchanged. Omitted parts keep their stored values. Returns the same object as `GET /v1/chat-defaults`.

Request:

```json
{
  "provider_id": "acme",
  "model": "demo-model",
  "reasoning_effort": "",
  "speed": "",
  "question_auto_select": true,
  "reply_language": "English"
}
```

- Supply a model choice (`provider_id` and `model`), `question_auto_select`, `reply_language`, or any combination. An empty object `{}` is rejected.
- When any model field (`provider_id`, `model`, `reasoning_effort`, or `speed`) is present, `provider_id` and `model` are required, the model must be an active model of an enabled provider (external agents are refused), `reasoning_effort` may be empty (model default) or any entry offered in that model's `reasoning_efforts`, and `speed` must be empty.
- `question_auto_select` (boolean, optional) updates the host-wide user-question auto-select preference without requiring a model choice.
- `reply_language` (string, optional) updates the host-wide reply language without requiring a model choice. Surrounding whitespace is trimmed; empty `""` resets to Auto (follow the user's language). At most 64 Unicode characters; newlines and control characters are rejected.
- Unknown fields are ignored. The body is at most 4096 bytes.

Response: `200`

The body is the `GET /v1/chat-defaults` object after the save. `defaults` and `effective` carry the saved provider, model, and `reasoning_effort`, with empty `speed`, alongside the current `question_auto_select` boolean and `reply_language` string.

Errors:

- `400` invalid json
- `400` provider_id and model are required
- `400` the default model must be a model of a provider, not an external agent
- `400` unknown or unavailable model
- `400` unsupported reasoning_effort for this model
- `400` speed currently requires an external agent model
- `400` reply_language must not contain newlines or control characters
- `400` reply_language must be at most 64 characters
- `500` Core has no home directory, or the setting could not be saved

Events: `chat_defaults.changed` when the default model, `question_auto_select`, or `reply_language` changed; otherwise none.

### PUT /v1/context-default

Auth: admin
Effect: Updates the default context mode for newly created conversations and/or the global automatic compaction threshold settings. Omitted fields keep their stored values. Conversations that already have a mode are unchanged. Returns the same object as `GET /v1/context-default`.

Request:

```json
{
  "mode": "window",
  "threshold_percent": 70,
  "threshold_max_tokens": 131072
}
```

- `mode` (optional) must be `summary` or `window`.
- `threshold_percent` (optional) must be `0` (reset to default `80`) or between `20` and `80`.
- `threshold_max_tokens` (optional) must be `0` (unlimited) or between `8192` and `10000000`.
- Unknown fields are rejected. The body is at most 128 KiB.

Response: `200`

```json
{
  "mode": "window",
  "threshold_percent": 70,
  "threshold_max_tokens": 131072
}
```

Errors:

- `400` invalid settings request
- `400` mode must be summary or window
- `400` threshold_percent must be 0 or between 20 and 80
- `400` threshold_max_tokens must be 0 or between 8192 and 10000000
- `500` the setting could not be saved or read

Events: none.

### PUT /v1/fallback-models

Auth: admin
Effect: Replaces the fallback chain. Entries that repeat an earlier provider and model are dropped. Each kept entry must be an active model of an enabled provider at the time of the save. Returns the same object as `GET /v1/fallback-models`.

Request:

```json
{
  "enabled": true,
  "models": [
    { "provider_id": "acme", "model": "demo-model" },
    { "provider_id": "acme", "model": "demo-small" }
  ]
}
```

- `enabled` defaults to false when omitted. `models` defaults to an empty chain when omitted, so a partial body clears the other half. At most 8 entries are accepted, counted before duplicates are dropped.
- Unknown fields are rejected. The body is at most 128 KiB.

Response: `200`

The body is the saved `{enabled, models}` object. `models` is `[]` when the chain is empty.

Errors:

- `400` invalid settings request
- `400` the fallback chain takes at most 8 models
- `400` not an active model of an enabled provider: `<provider_id>/<model>`
- `500` the setting could not be saved

Events: none.

### PUT /v1/memory

Auth: any key
Effect: Replaces the caller's user's memory settings and the two memory texts, when `version` is still the one from `GET /v1/memory`. Jobs and audit are not part of the body. An edit that drops an existing entry records that entry as forgotten and marks queued, running and failed reviews `superseded`. Returns the same object as `GET /v1/memory`, including the new `version`. Use that `version` for the next save.

Request:

```json
{
  "version": "0000000000000000000000000000000000000000000000000000000000000000",
  "user": "Prefers short answers.",
  "memory": "The demo service listens on port 15100.",
  "config": {
    "enabled": true,
    "review_enabled": true,
    "provider_id": "",
    "model": "",
    "skill_learning": false
  }
}
```

- `config`, `user`, `memory` and `version` are all required. `user` and `memory` may be `""`. `version` may not.
- `provider_id` and `model` must both be set or both be empty; `consolidate_provider_id` and `consolidate_model` follow the same rule. The route does not check that the model is on the provider list. Legacy clients sending `config.interval` have that field ignored.
- `user` and `memory` are each at most 8000 characters, counted in Unicode code points.
- Unknown fields are rejected (other than the ignored legacy `config.interval`). The body is at most 128 KiB.

Response: `200`

The body is the `GET /v1/memory` object after the save. Job `transcript` values are `""`.

Errors:

- `400` invalid settings request
- `400` complete memory snapshot required
- `409` choose both a provider and a model
- `409` memory exceeds its character limit
- `409` memory changed; refresh before saving
- `500` memory could not be opened, or the saved view could not be read. A failed read after a successful save still returns `500`; the save has been kept.

Events: none.

### PUT /v1/pre-prompt

Auth: admin
Effect: Replaces the pre-prompt text. Omitted `global`, `providers` or `models` are cleared. Returns the same object as `GET /v1/pre-prompt`.

Request:

```json
{
  "global": "Answer in English.",
  "providers": { "acme": "Prefer metric units." },
  "models": { "acme": { "demo-model": "Keep the answer under four sentences." } }
}
```

- Each text is at most 65536 bytes. A provider id or model id that is empty or only whitespace is refused.
- Unknown fields are rejected. The body is at most 128 KiB.

Response: `200`

The body is the stored object. `providers` and `models` are `{}` when empty. `global` is omitted when empty.

Errors:

- `400` invalid settings request
- `400` global pre-prompt is too long
- `400` invalid provider pre-prompt
- `400` invalid model pre-prompt provider
- `400` invalid model pre-prompt
- `500` the setting could not be saved or read

Events: none.

### PUT /v1/provider-settings

Auth: admin
Effect: Replaces the provider list and the selected provider, when `revision` is still the one from `GET /v1/provider-settings`. The connection `GET /v1/models` reports as `current` is then taken from the selected provider, or from the first enabled provider that has an active model. `"providers": []` clears the list and that connection. Returns the saved document, including a new `revision`.

Request:

The body is the `GET /v1/provider-settings` object. Send every provider you want to keep, including the detected maps. A field you omit on a provider is stored empty, except the key:

- `api_key` non-empty sets the provider's key. Empty or omitted keeps the key stored for that `id` (none for a new id).
- `clear_api_key: true` removes the stored key.
- `has_key`, as `GET` returns it, is accepted and ignored.

To save one switch at once while other edits are unsaved, send the last saved document (from `GET` or the previous save's response) with only that change, and its `revision`; then rebase the unsaved edits on the response, which carries the new `revision`.

- `revision` must be the current value. An empty or stale revision saves nothing.
- Provider `id` values are non-empty and unique, and none is `local-codex`. `selected_id` is empty or one of those ids.
- `base_url` is empty only when `enabled` is false. When set, it is `http` or `https`, has a host, and has no user name, password, query or fragment.
- `api_format` is empty, `chat_completions` or `responses`. `image_transport` is empty, `inline` or `files`, and `files` requires `responses`.
- Every `model_limits` entry has `context_window` from 4096 to 10000000 and `max_output` from 0 to 10000000. A `model_images` or `model_thinking` key must be a non-empty model id, and each `model_thinking` value must be `""`, `none`, `openai_effort`, `enable_thinking`, `thinking_object`, or `anthropic_thinking` (empty values are stripped on save).
- Unknown fields are rejected, including a second JSON value after the object. The body is at most 2 MiB.

Response: `200`

The body is the saved provider document, the same shape as `GET /v1/provider-settings` (no keys), with the new `revision`.

Errors:

- `400` invalid provider settings
- `400` unexpected data after provider settings
- `400` provider id must be nonempty and unique
- `400` provider ids starting with local- are reserved for external agents
- `400` `<id>`: base URL required
- `400` `<id>`: use an HTTP(S) provider URL without credentials, query or fragment
- `400` `<id>`: invalid API format
- `400` `<id>`: invalid image transport
- `400` `<id>`: Files image transport requires Responses
- `400` `<id>`: image capability requires a model id
- `400` `<id>`: invalid model limits
- `400` selected provider does not exist
- `400` the settings could not be written
- `409` `配置已在其他窗口更新，请重新加载后再修改` (the document changed since `revision` was read)

Events: `chat_defaults.changed` when the Settings default model changed; otherwise none.

### POST /v1/provider-settings/{id}/reveal-key

Auth: admin
Effect: Returns the stored API key for provider `{id}` on demand, with `Cache-Control: no-store`. Records an audit log entry (timestamp, provider id and caller identity, never the key value).

Request: no body.

Response: `200`

```json
{
  "api_key": "sk-example"
}
```

Errors:

- `401` missing or invalid access key
- `403` administrator key required
- `404` provider not found or no stored API key
- `500` could not read provider settings

Events: none.

### GET /v1/providers/quotas

Auth: admin
Effect: Returns the latest quota and balance view for every enabled configured provider that either supports an official balance endpoint (`https://api.deepseek.com/user/balance` or `https://openrouter.ai/api/v1/key`, validated strictly against the official HTTPS host with redirects disabled) or has passively captured HTTP rate-limit headers (`x-ratelimit-*`, `anthropic-ratelimit-*`, `Retry-After`) from Core's own model requests. Balance probes are cached for 5 minutes and never block this response: when a balance-capable provider is cold or stale, Core starts a shared background refresh, returns `checking: true`, and publishes `providers.quota` when it settles. API keys are never returned or included in errors.

Request: no body.

Response: `200`

```json
{
  "providers": [
    {
      "id": "deepseek",
      "name": "DeepSeek",
      "protocol": "openai",
      "supports_balance": true,
      "balance_source": "deepseek",
      "checking": false,
      "balance": {
        "source": "deepseek",
        "available": true,
        "balances": [
          { "currency": "CNY", "total": 100, "granted": 0, "topped_up": 100 }
        ],
        "updated_at": "2026-11-29T12:00:00Z"
      },
      "rate_limits": {
        "model": "deepseek-chat",
        "status": 200,
        "buckets": [
          { "kind": "requests", "limit": 500, "remaining": 498, "resets_at": "2026-11-29T12:01:00Z" },
          { "kind": "tokens", "limit": 1000000, "remaining": 985000, "resets_at": "2026-11-29T12:01:00Z" }
        ],
        "observed_at": "2026-11-29T12:00:00Z"
      }
    }
  ]
}
```

- `providers` is `[]` when no enabled provider has an official balance source or captured rate-limit headers.
- `supports_balance`: `true` when the provider points to a supported official HTTPS host and has an API key configured. `balance_source` (`deepseek` or `openrouter`) is omitted when `false`.
- `checking`: `true` while a balance probe is in flight.
- `balance`: normalized balance object or `null`. For DeepSeek: `source` (`deepseek`), `available`, `balances[]` (`currency`, `total`, optional `granted`, optional `topped_up`), `updated_at`. For OpenRouter: `source` (`openrouter`), `currency` (`USD`), optional `limit`, `remaining`, `limit_reset`, `usage`, `usage_daily`, `usage_weekly`, `usage_monthly`, `is_free_tier`, `updated_at`.
- `rate_limits`: latest passively observed HTTP rate-limit headers or `null`. `buckets[]` entries carry `kind` (`requests`, `tokens`, `input_tokens`, or `output_tokens`) and optional `limit`, `remaining`, `resets_at`. `retry_after_at` is present when the response included `Retry-After`.
- `error`: redacted error from the most recent failed balance probe, omitted when empty. Any previous successful `balance` stays populated alongside `error`.

Errors:

- `500` provider settings cannot be read

Events: `providers.quota` when a background balance refresh settles or new rate-limit headers are captured.

### POST /v1/providers/{id}/quota/refresh

Auth: admin
Effect: Forces a fresh official balance probe for one enabled provider, bypassing the 5-minute cache TTL (concurrent refreshes share one probe), and returns the updated provider quota entry. If the probe fails, any previously cached `balance` is preserved and `error` describes the redacted failure.

Path: `id` is the provider's configured id.

Request: no body.

Response: `200`, one entry matching the item shape of `GET /v1/providers/quotas`.

Errors:

- `400` provider is disabled, has no API key configured, or does not point to a supported official balance host
- `404` provider not found
- `500` provider settings cannot be read

Events: `providers.quota` when the refresh settles.

### PUT /v1/recap-settings

Auth: admin
Effect: Turns the recap switch on or off. The response is whether recaps are active after the save, which can stay false when the switch is on but the recap plugin cannot run.

Request:

```json
{ "enabled": false }
```

- `enabled` is required and is a boolean. Unknown fields are ignored. The body is at most 4096 bytes.

Response: `200`

```json
{ "enabled": false }
```

Errors:

- `400` enabled is required
- `404` plugin not found
- `500` the plugin list could not be read, or the switch could not be saved

Events: none.

### PUT /v1/recovery-settings

Auth: any key
Effect: Sets whether interrupted work continues on its own after Core starts. Returns the stored object. An ordinary key may change it.

Request:

```json
{ "auto_resume": false }
```

- `auto_resume` is required and is a boolean. Unknown fields are ignored. The body is at most 4096 bytes.

Response: `200`

```json
{ "auto_resume": false }
```

Errors:

- `400` invalid settings
- `409` update is preparing; try again after restart
- `500` the setting could not be saved
- `503` recovery is not running

Events: none.

### PUT /v1/running-input-settings

Auth: any key
Effect: Sets what a follow-up message does while a turn is running. `steer` folds it into the running turn. `queue` holds it until that turn finishes. `interrupt` interrupts the active step (or external-agent turn) and delivers the new message next without ending the run. An ordinary key may change it. A later `GET` returns this value.

Request:

```json
{ "mode": "queue" }
```

- `mode` must be `steer`, `queue`, or `interrupt`. Unknown fields are ignored. The body is at most 4096 bytes.

Response: `200`

```json
{ "mode": "queue" }
```

Errors:

- `400` mode must be steer, queue, or interrupt
- `500` Core has no home directory, or the setting could not be saved

Events: none.

### PUT /v1/utility-model

Auth: admin
Effect: Sets or clears the optional global Utility Model used by lightweight background tasks. Supply both `provider_id` and `model` to configure an active model of an enabled provider, or leave both empty to clear the setting. Returns the same object as `GET /v1/utility-model`.

Request:

```json
{
  "provider_id": "acme",
  "model": "demo-small"
}
```

- `provider_id` and `model` must both be set or both be empty (sending `{}` or `{"provider_id":"","model":""}` clears the setting).
- External agents (`local-*` or agent executor names) and plugin models (`plugin:*`) are refused.
- When set, the pair must match an active model of an enabled provider.
- Unknown fields are rejected. The body is at most 128 KiB.

Response: `200`

The body is the `GET /v1/utility-model` object after the save.

Errors:

- `400` invalid settings request
- `400` provider_id and model must both be set or both be empty
- `400` utility model must be a configured provider model, not an external agent
- `400` utility model must be a configured provider model, not a plugin
- `400` not an active model of an enabled provider: `<provider_id>/<model>`
- `500` Core has no home directory, or the setting could not be saved or read

Events: none.
