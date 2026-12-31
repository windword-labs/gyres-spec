# Conversations

A conversation is the unit a frontend lists, opens, and edits. These routes create and address one, return its timeline, and change its title, archive, pin, model, workspace, context, and recap. Sending a message and following a live run are separate routes.

Every JSON response is `application/json`. An error body is `{"error":"<message>","failure":{"code":"core_request_failed","message":"<message>","http_status":<status>,"details":"<message>"}}`. The `GET` transcript route also sends `Cache-Control: no-store`. Success is `200`. Empty arrays are `[]`, not `null`.

Many routes take either a session id or a lane handle in `{id}`. A lane is another path through the same conversation, branched from one message. The list contains only main conversations. Settings, the recap, and the seen mark belong to the lane named in the path. The workspace, the context epoch, and the context mode belong to the whole conversation: a lane handle reads and writes the same values as its session id. Archive, unarchive, pin, and unpin reject a lane handle before they check that the conversation exists.

Every conversation belongs to one Core user, its owner (the user of the key that created it; older conversations belong to the first user). A key sees and reaches only its own user's conversations, administrator keys included: every `/v1/sessions/{id}` route answers a conversation of another user with `404` `session not found` before it reads anything, the answer a conversation that does not exist gets, and the lists, `GET /v1/session-search` and the bulk routes leave other users' conversations out. A Core with one user (every Core today) answers exactly as before.

## Identifiers

A new session id looks like `2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789`: a UTC timestamp with `:` and `.` rewritten as `-` and cut to 19 characters, then `_`, then a UUID. A message id looks like `msg_3f2a1b0c-4d5e-6789-abcd-ef0123456789`. A turn id looks like `turn_3f2a1b0c4d5e6789abcdef0123456789`. Do not parse these.

A lane handle is `<session id>~<lane id>`, with exactly one `~`. The session id is 1 to 160 of `A–Z`, `a–z`, `0–9`, `-`, and `_`. The lane id matches `^[a-z0-9][a-z0-9_-]{0,47}$` and is not `main`. `~main` is not a handle. The bare session id is the main lane.

An id that was stored without one is reported as `legacy_`, the session id with any other character replaced by `_`, `_`, and the 0-based index. Clients should keep the `id` they were given.

Timestamps written by these routes (`created`, `modified`, `pinned_at`, `archived_at`, record `ts`, turn times, `updated_at`, recap `created_at`) are UTC `2026-10-14T12:04:05.000Z`. A terminal import's `imported_at` is UTC `2026-10-14T12:04:05Z`.

## Run state

`running` is true while this lane has a live run slot, including while that run is paused. `run_state` is separate:

- `running` while the slot is active and not paused.
- `pausing` while a pause was asked and work is still inside the run.
- `paused` while the slot is paused and that work has left.
- `waiting_children` while the slot says running and is waiting on children.
- Otherwise, if a task is still pending: `blocked` when the receipt store is blocked, when the task is marked blocked, or when its operation log says recovery would block it (for example a started call whose result was not saved); `paused` when it is paused; else `interrupted` (`running` only for a moment while a run starts or ends). This is the same state as [`GET /v1/sessions/{id}/run-state`](runs.md#get-v1sessionsidrun-state), which also gives the reason code.
- `idle` when none of that applies.

A list row can have `running: true` and `run_state: "paused"`. A leftover receipt can have `running: false` and `run_state` `interrupted`, `paused`, or `blocked`.

`unseen` is `""`, `result` (a completed run ended after the conversation was last marked seen), or `failed`. A cancelled run does not mark the conversation, and a child conversation (one with a parent) does not either. A scheduled task's run marks it only as its plan's `notify` level allows (see the scheduled tasks reference). On a live list row `unseen` is always present; `""` means nothing unseen. `unseen_kind` is who started that run: `user`, `scheduled`, `bot_task`, `external`, `wake`, `goal`, or `recovery`. It is omitted when `unseen` is `""` or the mark was written before this field existed.

## List rows

`GET /v1/sessions` without `archived=true` returns live rows, newest `modified` first (string order, which is chronological for the timestamp above). Pinned conversations stay in that order; `pinned_at` is only a marker. Bot conversations are omitted (hidden workers' conversations too: see the Bot tasks' `unlisted`), and so are a child conversation whose parent still exists and a companion side chat whose observed target conversation still exists (see `observes` below). A side lane is not its own row.

```json
{
  "path": "/data/sessions/2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789.jsonl",
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "created": "2026-10-14T12:04:05.000Z",
  "modified": "2026-10-14T12:10:00.000Z",
  "message_count": 4,
  "first_message": "Sketch the layout",
  "title": "Layout",
  "pinned_at": "2026-10-14T12:06:00.000Z",
  "model": {"provider_id": "example-provider", "model": "example-model"},
  "running": false,
  "run_state": "idle",
  "unseen": ""
}
```

- `path` is the transcript file on the Core host. Address the conversation by `session_id`.
- `created` is the `ts` of the first record on the main path, including a context record, or `modified` when there is none. `modified` is the transcript file's modification time.
- `message_count` counts records on the main path except context records. A tool result counts. Context records still appear in `GET /v1/sessions/{id}`.
- `first_message` is the text of the first user or assistant record on that path that is not a context record. Text blocks are joined with one space and trimmed. On a user message, a second text block that is a `<session_references>` wrapper is skipped. Tool results contribute no text. `""` when nothing qualifies. Always present.
- A context record has `metadata.contextUpdateKey` of `workspace_environment`, `current_date`, `bot_memory`, `workspace_roots_status`, `thread_ledger_seed`, or `thread_ledger_update`.
- `title` is omitted when no custom title is stored. Clients then show `first_message`.
- `pinned_at` is omitted when the conversation is not pinned. Pinning again keeps the original time.
- `model` is `{"provider_id","model"}` of the conversation's saved `settings` (`GET /v1/sessions/{id}/settings`), without reasoning effort or speed. It is omitted when no model is saved; a turn then uses the Settings default. An external-agent conversation carries the agent's provider id (`local-codex`, `local-grok`, `local-pi`, `local-claude`, `local-cursor`, `local-dsh`).
- `workspace`, when present, is the workspace view below. It is omitted when the conversation has no workspace, and also when that binding cannot be read.
- `scheduled`, when present, is `{"job_id","name","run_id"}` for a conversation a standalone scheduled run created.
- `origin`, when present on a list row, is only a Bot origin (below). A terminal import's origin is not on the list.
- `unseen_kind` is omitted when `unseen` is `""`. When present it is `user`, `scheduled`, `bot_task`, `external`, `wake`, `goal`, or `recovery`.
- `run_reason_code`, on a live list row, is the run state's `reason_code` (as `GET /v1/sessions/{id}/run-state` gives it) while `run_state` is `blocked`, `interrupted` or `paused`; omitted otherwise. `auto_resume_off` marks an interrupted task that waits for the owner instead of resuming by itself.
- `attention`, on a live list row, is what the conversation waits on the owner for besides approvals and questions: `capped`, `budget_limited`, `usage_limited` or `blocked` (the needs-attention status of the Task the row belongs to: its goal, its loop, or a standalone or Bot Task whose latest attempt ran there; archived Tasks never count), or `quota` (the last run failed at the provider's balance or rate limit and is still unseen; cleared with `unseen`). When several apply: `quota`, `usage_limited`, `budget_limited`, `capped`, `blocked`. `attention_reason` is the Task's reason in plain text (at most 200 characters), omitted when there is none and for `quota`. Both are omitted when nothing applies; older Cores omit them. Core publishes `sessions.changed` for the row when a Task's attention changes without a run ending.
- `side_chat_count`, on a live top-level row, is the count of live (non-archived) companion side chats observing this conversation; omitted when `0`.
- `observes`, on a row returned by `GET /v1/sessions?observes=<session_id>` (or an orphaned companion side chat whose target no longer exists), is the target conversation id this companion side chat observes; omitted on ordinary conversations.

`archived=true` (exactly that string; `1`, `True`, and a missing parameter are the live list) returns archived rows, newest `archived_at` first. Bot conversations (every Bot's) and hidden workers' conversations are omitted. Side lanes are not rows.

### Unified list

`all=1` (exactly that string) selects the unified list (#2198), which a client reads once `GET /v1/bot` says `unified_chats: true`. Every conversation is one kind there; a Bot's main chat, its channel chats and a Project's Coordinator only hold a role. Every Bot's chats are rows, the primary's and the specialists' (`GET /v1/bots`), each with its `bot_id`:

- Rows are every top-level conversation: the pinned chats, the Bot chats `/new` set aside, side and parallel chats (including `visible: true` Bot task threads), explicit `visible: true` (`!unlisted`) workspace/external-agent Bot task conversations, and the owner's conversations. A historical side chat branched from a listed conversation is a row of its own: its `session_id` is `<base>~<lane>`, it has no `first_message` or `message_count`, and its `modified` is its creation or its latest run's end. Rows stay newest `modified` first. Omitted: the supervisor's sessions, the Bot's hidden tasks and unlisted workers, a companion side chat whose observed target conversation still exists (query `observes=<session_id>` to list a conversation's companion side chats), and a subagent child whose parent still exists. A subagent child whose parent is gone is a row. A conversation the Bot only sent to is the owner's and is a row.
- `parent=<session_id>` lists that conversation's children instead: its subagents' conversations, and the hidden tasks and unlisted workers the Bot opened for tasks it started (the supervisor's under the main chat). With `parent` the list is unified whether or not `all=1` is sent.
- `archived=true` with `all=1` lists the archived rows (the archived row shape plus `bot_id`) with the same rules, the former Bot chats and the specialists' archived chats included.
- A row has these extra fields, all omitted when empty:
  - `role`: `main`, `channel:<kind>` or `coordinator`, the place the chat holds on its Bot (`bot_id`): a specialist's main chat and channel chats have `main` and `channel:<kind>` too, so a client tells the primary's from `bot_id` (the first Bot of `GET /v1/bots`). The primary's `main` only once it is configured (`GET /v1/bot` `configured`): before that, its main chat with messages is a row without a role, and an empty one is not listed. A lead's main chat is `coordinator`;
  - `bot_id`: the Bot whose chat the row is: its pinned chats, its parallel threads, the chats `/new` set aside, a specialist's every chat, and the side chats of these (a side chat: its base's Bot). Omitted for a plain conversation, including a scheduled run's own conversation (the run's `bot_id` is on `GET /v1/schedules`);
  - `thread`: `true` for an active parallel conversation owned by `bot_id` alongside its `main` chat (created via `POST /v1/bots/{id}/chats` or a native / cross-Bot `bot_task create` with `visible: true`, `role` is omitted);
  - `pinned_order`: the primary's chats only: `0` for its main chat, then `1`, `2`, … for its channel chats in kind order;
  - `project_id`: the workspace binding's Project;
  - `parent_session`: the conversation it was opened from;
  - `parent_run_id`, `parent_call_id`: for a subagent or external-agent child, the parent's run (`run_id` of `GET /v1/sessions/{id}/runs`) and the tool call that dispatched it; a follow-up dispatch moves them to that later run and call. `parent_call_id` is `""` for a child dispatched before Gyres recorded it whose parent's receipt no longer holds the link;
  - `lane`: `true` for a side chat; its `project_id` is its base's;
  - `ended`, `channel`: for a pinned chat `/new` set aside (any Bot's), when that happened and the channel kind it served (none for the main chat or a Coordinator). Such a row has no `role` but is still its Bot's chat, not a plain conversation (#2481, docs/bots.md "Earlier chats").
- `title` falls back to the title the Bot state keeps for a Bot chat with no title of its own (a Coordinator's: its Project's name).
- The list changes on `sessions.changed` and `session.*` events, and on `bot.changed` (roles and Projects).

Without `all` or `parent` the list is unchanged, and so is `GET /v1/bot`'s `chats`.

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "created": "2026-10-14T12:04:05.000Z",
  "modified": "2026-10-14T12:10:00.000Z",
  "message_count": 4,
  "first_message": "Sketch the layout",
  "title": "Layout",
  "archived_at": "2026-10-14T13:00:00.000Z",
  "bytes": 18432,
  "project_id": "3f1a2b4c-5d6e-7890-abcd-ef1234567890",
  "project_name": "Demo"
}
```

`bytes` is roughly what deleting the conversation frees, including files kept with it beyond the transcript. `project_id` and `project_name` are present when the conversation is bound to a project (`project_name` is omitted if that project was removed). `bot_id` is included on unified queries when the conversation belongs to a Bot. There is no `path`, `running`, `run_state`, `unseen`, `pinned_at`, `workspace`, or `origin`.

## Timeline

`GET /v1/sessions/{id}` returns the lane's current path. Each record:

```json
{
  "id": "msg_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "ts": "2026-10-14T12:04:05.000Z",
  "message": { "role": "user", "content": [{ "type": "text", "text": "Sketch the layout" }] },
  "turn": {
    "id": "turn_3f2a1b0c4d5e6789abcdef0123456789",
    "started_at": "2026-10-14T12:04:05.100Z",
    "finished_at": "2026-10-14T12:04:20.000Z",
    "status": "completed"
  },
  "shared": true
}
```

- `ts` is always present and may be `""`.
- `metadata` is omitted when empty. See below.
- `turn` is omitted on a record that belongs to no turn. A record belongs to at most one turn. `status` is `running` until the turn finishes. A finished turn is `completed`, `failed`, `cancelled`, or `interrupted`. A finish with no outcome is `interrupted`. `finished_at` is omitted while the turn is still running. The same turn object is shared by the records it covers. `context_truncated` is `true` when a compaction in that turn saved a checkpoint that left earlier history out of the model's context without a summary, because the summary failed (the run stream's `compaction_end` with `truncated: true`); the transcript itself is unchanged. Omitted otherwise.
- `shared` is `true` on the leading records of a side lane, the prefix it shares with the conversation it branched from. Those indexes cannot be edited or deleted. Omitted otherwise.

`history_version` is an opaque string. Compare it; do not parse it. It changes when the transcript or the turn placement changes. It is two parts joined by `-`. Before any side lane exists, each part is the file size and modification time in base 36, or `0` when that file is missing. Once another lane exists, each part is `l` plus an end offset in base 36, and each lane has its own value.

`history_cursor`, when present, is the transcript half of the version these records were read at. It is omitted when the read could not pin one version. A live run stream accepts it as the `history_cursor` query.

`branch`, only for a side lane:

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "lane": "side1",
  "from_message_id": "msg_aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
  "shared_count": 2
}
```

`from_message_id` is the message the lane branched from, or `""` when it branched at the start or that id cannot be read. `shared_count` is how many leading records have `shared: true`.

`parent_session` is included when task records are kept: the parent conversation id, or `""` when there is none. It is omitted when task records are not kept. A subagent or external-agent child also has `parent_run_id` and `parent_call_id`, as in the conversation list above.

`executor` is `gyres` unless an external agent owns the conversation, then `codex`, `grok`, `pi`, `claude`, `cursor`, or `dsh`. If more than one binding is present, the last one applied wins, in that order, so dsh wins over Cursor, Claude, pi, Grok, then Codex. `executor_model` is that binding's model. `executor_options` for Codex is `{"reasoning_effort","service_tier"}`, either of which may be `""`. For Grok, pi, Claude, Cursor and dsh it is `{"reasoning_effort"}` only (always `""` for Cursor).

`origin` is a Bot origin, unless a Codex, Grok or Claude binding carries a terminal origin, which replaces it. pi does not set `origin`.

```json
{ "source": "bot", "bot_session_id": "2026-10-14T11-00-00_aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee", "task_id": "bot_0123456789abcdef0123456789abcdef", "dispatcher_bot_id": "bot-0123456789abcdef" }
```

A Bot origin is present when a visible task that has not been adopted opened the conversation. `source` is `bot`; `dispatcher_bot_id` is omitted when unavailable.

```json
{
  "agent": "codex",
  "source": "terminal",
  "conversation_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "title": "Imported chat",
  "model": "example-model",
  "reasoning_effort": "medium",
  "sandbox": "workspace-write",
  "sandbox_changed_to": "workspace-write",
  "imported_at": "2026-10-14T12:04:05Z",
  "dropped": { "thinking": 1, "images": 2, "compaction": 1, "other": 1 },
  "complete": true
}
```

`agent` is `codex` or `grok`. `source` is `terminal`. `conversation_id` is this Gyres conversation. `complete` is true once the import finished. `title`, `model`, `reasoning_effort`, `sandbox`, `sandbox_changed_to`, and `dropped` are omitted when empty. `dropped` counts records the import did not copy; keys that appear are `thinking`, `images`, `other`, and for Codex also `compaction`.

`cwd`, `cwd_kind` (`project` or `scratch`), and `workspace` are present when a workspace is bound. A failure reading the workspace or an agent binding is `500`.

## Metadata

Omitted as a whole when empty. Field names are camelCase.

- `skill`: `{"name"}`.
- `authorId`, `authorParticipantId`, `dispatchId`: strings.
- `targetParticipantIds`: array of strings.
- `backgroundTrigger`: `{"kind","triggerId","label"}`. `label` is omitted when unset. A scheduled run's prompt has `kind` `schedule` and `triggerId` the plan id (rows written since this field was set there).
- `internalMessage`: `subAgentCompletion`, `turnAborted`, `dateStampReminder`, `goalContinuation`, `contextUpdate`, `coreMessage`, `botTaskResult`, `wake` (the hidden first message of a turn a [wake](runs.md#wakes) started), or `harnessSwitch` (a display-only divider written when a conversation switches between Gyres and an external agent or between two external agents).
- `harnessSwitch`: `{"fromExecutor","fromLabel","toExecutor","toLabel","turns","toolCalls","omitted","handoff"}` on a `harnessSwitch` divider record (`omitted` and `handoff` omitted when false/empty). Records the deterministic bounded context handoff carried into the target harness.
- `contextEpoch`: string.
- `contextUpdateKey`: string. The values listed under list rows mark a context record.
- `ledgerSeenIds`: array of strings on `thread_ledger_seed` and `thread_ledger_update` context records, naming the active Fact Ledger entry IDs carried by that row.
- `importedFrom`: `terminal` when the record was copied from a terminal session.
- `source`: `bot` when the Bot sent the message into a conversation it opened, `schedule` for a Core-delivered report in a Bot chat, `peer` for a peer Bot's question, or `plugin:<name>` when a plugin sent it.
- `targetSessionId`: on a notice Core recorded in a Bot chat about another conversation (an idle reminder), that conversation's id.
- `report`: `{"kind","step","title","conversation_title","needs_decision"}` on a Core-written system report or peer question stored as a `user` record so the model reads it while clients render it as a report block rather than the owner's bubble. `kind` is `schedule`, `supervisor`, `reminder`, `task`, or `peer`. `step` (for `supervisor`: `milestone`, `escalate`, or `complete`), `title`, `conversation_title` (for `task`: the latest attempt conversation's title when distinct from `title`), and `needs_decision` (`true` when waiting on the owner's decision) are omitted when empty or false. Older records without `report` carry `source` `schedule` or `peer` alone.

## Messages

`message.role` is `user`, `assistant`, or `tool_result`. On input, `toolResult` is accepted and stored as `tool_result`. `content` is never `null`; an empty message has `[]`.

User:

```json
{ "role": "user", "content": [{ "type": "text", "text": "Sketch the layout" }] }
```

Only `role` and `content` are on the wire.

Assistant:

```json
{
  "role": "assistant",
  "content": [{ "type": "text", "text": "Done." }],
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 12,
    "output_tokens": 4,
    "cache_read_tokens": 0,
    "cache_write_tokens": 0
  },
  "error_message": null
}
```

- `stop_reason` is `end_turn`, `tool_use`, `max_tokens`, `error`, or `aborted`. On input, a missing `stop_reason` is stored as `end_turn`.
- `usage` always includes the four token counts (0 included). `cache_usage_reported` is added when true.
- `error_message` is always present: a string, or `null`. Credentials are stripped.
- `failure`, when `error_message` was set, is `{code, message, details, http_status}`. Display `failure.message`. `error_message` is the safe original. `details` is that same safe text. `http_status` is omitted when the failure did not carry one. `code` is `request_failed`, `invalid_request`, `authentication_failed`, `permission_denied`, `not_found`, `timeout`, `request_too_large`, `unsupported_media`, `rate_limited`, `service_unavailable`, or `connection_failed`. This is not the route error's `core_request_failed`.
- `duration_ms` is the model call that produced the reply, from sending the request to the end of its stream, in milliseconds. It is omitted when unset (older messages, replies Core built itself).
- `request_id` and `step` name that model call: the `request_id` and `step` of its usage rows and of the `usage` event. Each is omitted when unset (older messages, replies Core built itself, `step` outside a run's steps).
- `provider_id` and `model` name the model that answered that call (the fallback model when one answered). `started_at` (RFC 3339) is when the request went to the provider, the start of `duration_ms`, and `first_token_at` when its stream delivered the first output; with `duration_ms` they give the call's output speed and first-token latency. Each is omitted when unset (older messages, replies Core built itself); `first_token_at` is also omitted when nothing streamed.
- `kind`, when set, is `compaction_summary`, `stopped`, `truncated`, or `failed_attempt`.
- `fallback`, when a fallback model answered: `provider_id`, `model`, `from_provider_id`, `from_model`, `reason`, and `status` (omitted when there was no HTTP status). `reason` is `rate_limit`, `server_error`, `timeout`, `network`, `model_not_found`, `auth`, or `balance`.
- `provider_history`, when present: `memory_version` (omitted when empty), `scope`, and `output` (an array of JSON values). It is opaque replay data. A client can ignore it for display.

Tool result:

```json
{
  "role": "tool_result",
  "tool_call_id": "call_1",
  "tool_name": "present_file",
  "content": [{ "type": "text", "text": "saved" }],
  "is_error": false
}
```

`is_error` is always present. On input, `toolCallId`, `toolName`, and `isError` are accepted and stored under the snake_case names. `details` is omitted when empty; its shape depends on the tool. `adjusted_input`, when present, is the arguments the call ran with after a BeforeTool hook rewrote them; the `tool_use` input stays what the model sent, and a client shows `adjusted_input` on the tool row instead. Optional; older Cores never send it.

Content blocks carry only the fields of their `type`:

- `text`: `type`, `text`, and `input_reference` when true.
- `image`: `type`, `data` (the image payload), `mime_type`.
- `thinking`: `type`, `thinking`, `signature` (present even when `""`).
- `redacted_thinking`: `type`, `data`.
- `tool_use`: `type`, `id`, `name`, `input`. `input` is JSON, `null` when empty.
- `tool_result`: `type`, `tool_use_id`, `content`. Each item is `{"type":"text","text"}` or `{"type":"image","data","mime_type"}`.

## Workspace view

`GET` returns JSON `null` when the conversation has no workspace. Otherwise:

```json
{
  "project_id": "demo",
  "roots": ["/projects/demo", "/projects/demo/library"],
  "follow_primary": true,
  "cwd": "/projects/demo",
  "kind": "project",
  "library": "/projects/demo/library",
  "chat_dir": "/projects/demo/chats/layout",
  "status": {
    "available": true,
    "directories": [{ "path": "/projects/demo", "available": true }]
  }
}
```

- `kind` is `project` or `scratch`. `cwd` and `kind` are always present.
- `project_id`, `roots`, `follow_primary`, `library`, `chat_dir`, `child_root`, `worktree_root`, `worktree_branch`, `worktree_base`, `managed_worktree`, and `list_item_id` are omitted when empty or false. `id` (a UUID) is set on a scratch workspace and omitted otherwise. `follow_primary` means `cwd` tracks the project's primary directory. `list_item_id` names the bound project list item when the conversation shares a Project Thread Fact Ledger.
- `child_root` is the directory a child conversation was given when that directory is not one of the parent's.
- `worktree_root`, `worktree_branch`, `worktree_base`, and `managed_worktree` are set when the conversation is bound to a sibling or Core-managed git worktree of a project; `roots` then lists `worktree_root` followed by `library` and `chat_dir` (not the project's main checkout). `managed_worktree` is true only for worktrees provisioned by Core.
- `status.available` is false when `cwd` or, for a project, its primary directory cannot be used. An extra root is listed with `available: false` but does not by itself clear `status.available`. A project library or conversation directory that has not been created yet still counts as available.
- `directories[].reason` is omitted when the directory is usable. When `cwd` is no longer inside the project it is `current directory no longer belongs to this project; choose another location`. A path that fails the directory check carries that check's text, such as `use an absolute directory path on the Core host` or `invalid project cwd "..."`.

## External agents

Codex, Grok, pi, Claude, Cursor, and dsh can own a conversation. Their provider ids are `local-codex`, `local-grok`, `local-pi`, `local-claude`, `local-cursor`, and `local-dsh`. Routes that refuse a history or workspace change answer `409` `{Label} owns this conversation history and workspace; start a new conversation to change them`. `{Label}` is `Codex`, `Grok`, `pi`, `Claude`, `Cursor`, or `dsh`. A failure while reading the binding is refused the same way; when no name is known the label is `An external agent`. The context routes use a different sentence, and only when a binding is found: `{Label} owns its conversation context`.

### GET /v1/sessions

Auth: any key
Effect: Lists the caller's user's conversations. The live list is the default. `archived=true` lists archived conversations instead. `observes=<session_id>` lists the live companion side chats observing one target conversation, oldest creation time first.

Query:

- `archived` (string). Exactly `true` selects the archived list (when `observes` is omitted). Any other value, including omitted, selects the live list.
- `all` (string). Exactly `1` selects the [unified list](#unified-list).
- `parent` (string). A conversation id: its children, in the unified list.
- `observes` (string). A conversation id owned by the caller's user: returns all live (non-archived) companion side chats observing that conversation, sorted oldest creation time first (chronological tab order), each carrying `observes` and its live run state.

Request: no body.

Response: `200`

```json
{ "sessions": [] }
```

`sessions` is the live rows, the observed companion side-chat rows, or the archived rows above. An empty list is `[]`.

Errors:

- `404` `session not found` (when `observes` names a conversation that does not exist or belongs to another user)
- `500` the list could not be read

Events: none.

### POST /v1/sessions

Auth: any key
Effect: Creates an empty main conversation owned by the caller's user and stores the Core default context mode (`window` only when that default is exactly `window`, otherwise `summary`). When `observes` is given, links the new conversation as a read-only companion side chat observing that target conversation and copies the target's workspace directories without transferring git worktree ownership. Companion side chats always run on a native provider model with read-only tools and receive an ephemeral live snapshot of the observed conversation (committed turns plus any unsaved in-flight streaming state) on each turn.

Request: optional JSON object (at most 4096 bytes); an empty body is accepted.

```json
{
  "observes": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "title": "Side question"
}
```

- `observes` (string, optional). Trimmed. Target conversation id owned by the caller's user to observe as a companion side chat. Must not itself be a companion side chat.
- `title` (string, optional). Normalized like `PATCH /v1/sessions/{id}` (at most 100 characters); omitted or empty leaves the title unset.

Response: `200`

Without `observes`:

```json
{ "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789" }
```

With `observes`:

```json
{
  "session_id": "2026-10-14T12-08-00_7c8d9e0f-1a2b-3c4d-5e6f-708192a3b4c5",
  "observes": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789"
}
```

Errors:

- `400` `invalid json`
- `400` `title is too long (100 characters at most)`
- `400` `cannot observe another side chat`
- `403` the credential has no user (a key whose record cannot be read)
- `404` `session not found` (`observes` does not exist or belongs to another user)
- `500` the conversation could not be created. If storing the context mode, companion link, or title fails, the new conversation is removed.

Events: `sessions.changed` for the new conversation, and also `sessions.changed` for the observed target conversation when `observes` is set (so `side_chat_count` updates live).

### GET /v1/sessions/{id}

Auth: any key
Effect: Returns one lane's timeline and the conversation fields a client needs to open it. A lane handle selects that lane; the bare session id selects main. Supports conditional requests with `ETag` and `If-None-Match` (`304 Not Modified`), and optional tail-first backward pagination with `tail` and `before`. Sends `Cache-Control: private, no-cache` and exposes `ETag` to browsers.

Path: `id` session id or lane handle.

Query:

- `tail` (integer, optional). A positive integer (`>= 1`). Returns the newest complete turns ending at the upper bound (the end of the lane, or the record strictly before `before`), covering at least `tail` records (or all remaining records when fewer exist) by extending the start of the window backward to a complete turn boundary so a turn is never split across pages. Omitted without `before` returns the full timeline; omitted with `before` returns every record strictly before `before`.
- `before` (string, optional). A message `id` on the lane's current path. Restricts the response to records strictly earlier than that message. When `before` is the lane's first record, the response is `200` with `records: []` and `has_more: false`. When `before` is not on the lane's current path, the response is `400` (never `404`).

Request: no body. May include `If-None-Match` with an `ETag` from a prior response for the same session and query window (comma-separated tags, weak `W/` tags, and `*` are accepted).

Response: `200`, or `304 Not Modified` with an empty body when `If-None-Match` matches the current `ETag`. Both `200` and `304` include `ETag` and `Cache-Control: private, no-cache`. The `ETag` incorporates the lane, `history_version`, the query window (`tail`, `before`), and the session metadata fields returned in the body, so responses for different windows never collide and changes to the transcript, run state, title, or workspace invalidate it.

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "records": [],
  "has_more": false,
  "total_records": 0,
  "running": false,
  "run_state": "idle",
  "executor": "gyres",
  "history_version": "0-0"
}
```

`records` is the selected window of the timeline above (the full timeline when `tail` and `before` are omitted), including context records the list skips. `has_more` is `true` when earlier records exist before `records[0]`, and `false` otherwise. `next_before` is present only when `has_more` is `true` and gives the message `id` to pass as `before` to load the preceding page. `total_records` is the total number of records on the lane's full path. On a side lane, each returned record keeps its `shared` flag and `branch` is always computed from the full lane path (`shared_count` counts the full shared prefix even when a page starts after it). `running` is true if a run slot existed before the read or still exists after it. Optional fields, when present, are `next_before`, `history_cursor`, `title`, `observes` (the target conversation id when this conversation is a companion side chat), `branch`, `origin`, `parent_session`, `executor_model`, `executor_options`, `cwd`, `cwd_kind`, and `workspace`, as specified above. `worker_project_id` is present when the conversation is a worker of a project: a Bot task's conversation (a hidden worker or a visible task, not an adopted conversation) or a standalone Task's attempt, the ones `GET /v1/projects/{project}/activity` lists for that project. A conversation that is only bound to the project (`workspace.project_id`) does not have it.

Errors:

- `400` `tail must be a positive integer`
- `400` `before message not found`
- `404` session not found
- `500` the timeline, an agent binding, or the workspace could not be read

Events: none.

### GET /v1/sessions/{id}/transcript

Auth: any key
Effect: Returns a text-only, size-capped view of the same lane path. It has no turns, metadata, or usage. The response sends `Cache-Control: no-store`.

Path: `id` session id or lane handle.

Request: no body.

Response: `200`

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "transcript_size": 4096,
  "truncated": false,
  "omitted": 0,
  "records": [
    {
      "id": "msg_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
      "ts": "2026-10-14T12:04:05.000Z",
      "role": "user",
      "text": "Sketch the layout"
    }
  ]
}
```

- `transcript_size` is the transcript file's size in bytes, or, once the conversation has another lane, this lane's end offset. A missing transcript is `0`. `PUT` recap sends this number back as `if_transcript_size`.
- Each text field is clipped in Unicode code points: message text at 16000, a tool call's `input` at 2000, a tool result's text at 8000. A clipped value ends with `…`.
- The view keeps the newest records that fit in 2097152 bytes of JSON, plus one byte counted per record. The first user record that is not internal is always kept, even when it falls outside that tail.
- `omitted` is how many records were left out. `truncated` is true when `omitted` is greater than 0.
- `internal` is true when `metadata.internalMessage` is set, and is omitted otherwise. `source: "bot"` alone does not set it.
- `tool_calls` is present for an assistant record that used tools: `{id, name, input}`. `input` is the tool's JSON as clipped text, not an object.
- A tool result adds `tool_call_id`, `tool_name`, and `is_error`. `is_error` is omitted when false.
- `ts` and `text` are omitted when empty.

Errors:

- `404` session not found
- `500` the transcript could not be read

Events: none.

### PATCH /v1/sessions/{id}

Auth: any key
Effect: Sets or clears the lane's title. Whitespace is trimmed and each run of whitespace, including newlines, becomes one space. A title longer than 100 Unicode code points is rejected. An empty result clears the title, and the list falls back to `first_message`. A lane handle names that lane's title. Any Bot chat (including a Bot's main chat and parallel threads) updates both the conversation title and the Bot's chat list, and its title cannot be cleared.

Path: `id` session id or lane handle.

Request:

```json
{ "title": "Layout" }
```

- `title` (string) is required. The body is at most 4096 bytes. Other fields are ignored.

Response: `200`

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "title": "Layout"
}
```

`title` is the normalized value, `""` when the title was cleared.

Errors:

- `404` session not found
- `400` title is required
- `400` title is too long (100 characters at most)
- `400` a Bot chat needs a title
- `500` the title could not be saved

Events: `sessions.changed` when a non-Bot title actually changes. The same title again publishes nothing. A Bot rename always publishes `sessions.changed` and `bot.changed` (`bot.changed` has no `session_id`).

### DELETE /v1/sessions/{id}

Auth: any key
Effect: Deletes a main conversation and the files kept for it, cancelling and deleting any companion side chats that observe it. Deleting a companion side chat removes only that side chat (never the observed target conversation or its git worktree). A lane handle closes that lane only: its rows leave the open path, and the conversation and its other lanes stay. Closing a lane is refused while that lane's run slot is held. Deleting the whole conversation is refused while a lane is running or still has a task, while Bot side chats branched from it still exist, or when it is a configured Bot's sole active main chat (when another live unarchived active parallel thread exists for that Bot, the first such thread is promoted to `main_session_id` before deleting the old chat).

Path: `id` session id or lane handle.

Query: optional `force_worktree=1` (or `true`) forces physical removal of a Core-managed git worktree even when it has uncommitted changes or unmerged commits. Never affects user-created sibling worktrees.

Request: no body.

Response: `200`

```json
{ "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789~side1" }
```

`session_id` is the id that was given. When the deleted conversation owned a Core-managed git worktree, the response also carries `worktree` (`{status, path, branch?, dirty?, unmerged_commits?, reason?}` with `status` of `removed`, `preserved`, or `missing`). Without `force_worktree=1`, a dirty or unmerged managed worktree is preserved on disk (`status: "preserved"`).

Errors:

- `404` session not found (unknown id, or a lane that is not open)
- `409` turn already running
- `409` `delete the side chats branched from this chat first: ` followed by those chats' titles
- `409` the conversation is one of the Bot supervisor's hidden sessions (Core prunes them itself)
- `409` the conversation is a project's current Coordinator chat (`POST /v1/bot/chats/{id}/new` sets it aside first)
- `500` the conversation could not be removed. `Cannot remove conversation images` means the conversation itself is already gone and only its images could not be removed. A failure before removal leaves the conversation in place.

Events: deleting a main conversation publishes `sessions.changed` (and `sessions.changed` for its observed target conversation when the deleted conversation was a companion side chat, or for each companion side chat removed alongside a deleted target conversation), and also `bot.changed` when the id is a Bot chat. Closing a lane publishes `session.messages` and `sessions.changed`, and also `bot.changed` when this Core keeps Bot state, even if the lane was not a Bot chat. `bot.changed` has no `session_id`.

### POST /v1/sessions/{id}/archive

Auth: any key
Effect: Archives the conversation so it leaves the live list and appears on the archived list. Archiving removes a pin. Archiving a conversation that is already archived changes nothing and publishes no event. A lane handle is rejected even when the conversation does not exist.

Path: `id` session id.

Request: no body.

Response: `200`

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "archived": "true"
}
```

`archived` is the string `"true"`, not a boolean.

Errors:

- `400` this action applies to the whole conversation; use its session id
- `404` session not found
- `409` turn already running (a run slot exists, including a paused one)
- `500` the conversation could not be archived

Events: `sessions.changed` when the conversation was not already archived.

### POST /v1/sessions/{id}/unarchive

Auth: any key
Effect: Returns an archived conversation to the live list. It does not restore a pin. A conversation that was not archived still answers `200` and still publishes `sessions.changed`. A lane handle is rejected even when the conversation does not exist. A running conversation can be unarchived.

Path: `id` session id.

Request: no body.

Response: `200`

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "archived": "false"
}
```

`archived` is the string `"false"`.

Errors:

- `400` this action applies to the whole conversation; use its session id
- `404` session not found
- `500` the conversation could not be restored

Events: `sessions.changed`

### POST /v1/sessions/archived/delete

Auth: any key
Effect: Deletes the caller's user's archived conversations. `older_than_days` of `0`, or an empty body, deletes every archived conversation that can be removed. A positive value deletes those whose `modified` is strictly before now minus that many 24-hour days (`modified` is parsed as a timestamp with a fraction). Each conversation removed publishes `sessions.changed`. Bot conversations are not offered and are not counted. A conversation whose `modified` cannot be parsed, or that is not old enough, is not counted. One that is no longer archived, or whose modification time changed after it was listed, is left and not counted. A running conversation, a pinned one, or a delete that fails increments `skipped`. If storage becomes unavailable the scan stops and the response is still `200` with the counts so far.

Request:

```json
{ "older_than_days": 30 }
```

- `older_than_days` (integer, optional) is `0` to `36500`. Absent or an empty body means `0`. The body is at most 4096 bytes.

Response: `200`

```json
{ "deleted": 2, "skipped": 1, "freed_bytes": 36864 }
```

`freed_bytes` sums the same byte accounting as the archived list's `bytes`.

Errors:

- `400` invalid request
- `400` older_than_days must be between 0 and 36500
- `500` the archived list could not be read

Events: `sessions.changed` once for each conversation removed.

### POST /v1/sessions/{id}/pin

Auth: any key
Effect: Pins the conversation. The list row then includes `pinned_at`. Pinning an already pinned conversation keeps the original time and publishes nothing. A lane handle is rejected even when the conversation does not exist. A running conversation can be pinned. An archived one cannot.

Path: `id` session id.

Request: no body.

Response: `200`

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "pinned": true
}
```

`pinned` is a boolean.

Errors:

- `400` this action applies to the whole conversation; use its session id
- `404` session not found
- `409` archived conversations cannot be pinned
- `500` the pin could not be saved

Events: `sessions.changed` when the conversation was not already pinned.

### POST /v1/sessions/{id}/unpin

Auth: any key
Effect: Removes the pin. Unpinning a conversation that is not pinned publishes nothing. A lane handle is rejected even when the conversation does not exist.

Path: `id` session id.

Request: no body.

Response: `200`

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "pinned": false
}
```

Errors:

- `400` this action applies to the whole conversation; use its session id
- `404` session not found
- `500` the pin could not be removed

Events: `sessions.changed` when the conversation was pinned.

### POST /v1/sessions/{id}/seen

Auth: any key
Effect: Marks this lane seen. It writes only while `unseen` is not `""`, and it is safe to call again.

Path: `id` session id or lane handle.

Request: no body.

Response: `200`

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "changed": true
}
```

`changed` is false when nothing was unseen.

Every call, changed or not, also tells Core the owner is looking at the conversation: the Bot's idle reminder for it waits until 2 minutes have passed without one (see the Bot reference). A client that shows a conversation may repeat the call, for example once a minute while its window is focused.

Errors:

- `404` session not found
- `500` the seen mark could not be saved

Events: `sessions.changed` when `changed` is true, and also `bot.changed` when the conversation is a Bot chat (a Bot's `unseen` reads its main chat's mark).

### POST /v1/sessions/seen

Auth: any key
Effect: Marks every main conversation of the caller's user seen, archived ones included, and, for the first user, every finished scheduled-task result read. After it, no list row has `unseen` set and the scheduled tasks' `unread` count is `0`, so a badge built from either reaches zero. Side lanes keep their own marks. Safe to call again. When the scheduler is not running or its storage is unavailable, the conversations are still marked and `runs_read` is `0`.

Request: no body.

Response: `200`

```json
{
  "sessions": ["2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789"],
  "runs_read": 2
}
```

`sessions` lists the conversations that were unseen and are now seen (`[]` when none). `runs_read` counts the results it marked read.

Errors:

- `500` a seen mark or a result could not be saved; marks written before the failure stay

Events: `sessions.changed` for each conversation in `sessions`, and `bot.changed` for each of them that is a Bot chat; `schedules.changed` when a result was marked read.

### POST /v1/sessions/{id}/fork

Auth: any key
Effect: Copies a prefix of this lane's path into a new main conversation. Message ids are new. Timestamps and metadata are copied. The workspace is not copied. The context mode is copied; if that cannot be stored, the new conversation is removed. The model and title are copied when that copy succeeds; a failure there still returns the new conversation. Snapshots named by kept successful `present_file` results are copied, and missing snapshots are skipped. An external agent that owns the source refuses the fork before the missing-conversation check.

Path: `id` session id or lane handle of the source.

Request:

```json
{ "keep_count": 4 }
```

- `keep_count` (integer, optional) is how many leading records to keep. Omitted or `null` keeps all of them. `0` keeps none. A value past the end keeps all. A negative value is rejected. An empty body is accepted. Other JSON is rejected. Other fields are ignored.

Response: `200`

```json
{
  "session_id": "2026-10-14T12-11-00_aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
  "source_session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789~side1"
}
```

`source_session_id` is the id that was given, which may be a lane handle. `session_id` is the new main conversation.

Errors:

- `409` `{Label} owns this conversation history and workspace; start a new conversation to change them`
- `404` session not found
- `400` invalid json
- `400` keep_count must be >= 0
- `500` the fork could not be written, or the context mode could not be stored (the new conversation is then removed)

Events: `sessions.changed` for the new conversation, and a second `sessions.changed` for it when the model and title were copied or there was nothing to copy.

### DELETE /v1/sessions/{id}/messages/{index}

Auth: any key
Effect: Drops this lane's record at `index` and every record after it. Index 0 rewinds the lane to empty. The index in the response is the index that was given, not a new length. An external agent that owns the conversation refuses this before the missing-conversation check. The run slot is taken before the index is parsed, so a running lane is `409` even when the index is bad.

Path: `id` session id or lane handle. `index` is the 0-based index on that lane's current path, the `records` array from `GET /v1/sessions/{id}`.

Request: no body.

Response: `200`

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "index": 2
}
```

Errors:

- `409` `{Label} owns this conversation history and workspace; start a new conversation to change them`
- `404` session not found
- `409` turn already running
- `400` invalid index (not an integer)
- `400` `index N out of bounds (session length M)` (also a negative integer)
- `409` `message N is in the shared history (first M messages)`
- `500` the path could not be updated

Events: `session.messages`

### PUT /v1/sessions/{id}/messages/{index}

Auth: any key
Effect: Replaces the record at `index` and drops every record after it. The replacement is a new record with a new id. The same external-agent, running, bounds, and shared-prefix rules as delete apply. The run slot is taken before the body is read.

Path: `id` session id or lane handle. `index` as on delete.

Request:

```json
{
  "message": {
    "role": "user",
    "content": [{ "type": "text", "text": "Sketch the layout again" }]
  }
}
```

- `message` is a user, assistant, or tool-result message, in the shapes above. `role` is required. User and assistant messages need `content`. A tool result needs `tool_call_id`, `tool_name`, and `content`. A missing or empty-role message is `missing message`. A body that is not that object is `invalid json`.

Response: `200`

```json
{
  "session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
  "index": 2
}
```

Errors:

- `409` `{Label} owns this conversation history and workspace; start a new conversation to change them`
- `404` session not found
- `409` turn already running
- `400` invalid index
- `400` invalid json
- `400` missing message
- `400` `index N out of bounds (session length M)`
- `409` `message N is in the shared history (first M messages)`
- `500` the path could not be updated

Events: `session.messages`

### GET /v1/sessions/{id}/settings

Auth: any key
Effect: Returns the model saved for this lane and the model a later turn uses when the turn does not name one. A lane handle reads that lane's settings.

Path: `id` session id or lane handle.

Request: no body.

Response: `200`

```json
{
  "settings": {
    "provider_id": "example-provider",
    "model": "example-model",
    "reasoning_effort": "",
    "speed": "",
    "updated_at": "2026-10-14T12:08:00.000Z",
    "updated_by": "0123456789abcdef01234567",
    "title": "Layout"
  },
  "effective": {
    "provider_id": "example-provider",
    "model": "example-model",
    "reasoning_effort": "",
    "speed": ""
  },
  "active_executor": "gyres"
}
```

- `settings` is `null` when no model is saved. A title with no model still returns `null`. When present, `provider_id`, `model`, `reasoning_effort`, `speed`, and `updated_at` are always included. Empty `reasoning_effort` or `speed` means the model's default. `updated_by` is the id of the access key that saved the choice, never the secret, and is omitted when unset. `title` is omitted when unset. `PUT` settings does not change `title`.
- `effective` is the saved choice, else the Settings default, else the first available model. A saved external-agent model on a Bot conversation counts as unset. The four fields are always present; `reasoning_effort` and `speed` may be `""`.
- `active_executor` is the harness currently bound to or active in this conversation: an external agent executor id (`codex`, `grok`, `pi`, `claude`, `cursor`, `dsh`) while bound to one, `"gyres"` when the conversation has prior native history, or `""` on a fresh empty conversation. Comparing `active_executor` with the harness of `settings` / `effective` tells clients whether a mid-conversation harness switch is pending for the next message.
- In a Bot chat (main chat, side chat or channel chat) the conversation has no model of its own: it runs on the model of the chat's own Bot. `settings` is that Bot's model (or `null` when unset), `effective` is the Bot's model, else the Settings default, else the first available model, and `bot` is `{"scope": "bot", "bot_id", "bot_model", "task_model", "follows_default"}`: `bot_id` is the chat's Bot (an `id` from `GET /v1/bots`), each model `{provider_id, model, reasoning_effort, speed}` or `null` when unset, and `follows_default` is `true` while the Bot has no model of its own, so the chat follows the Settings default (and moves with it). A Bot never runs on another Bot's model: a specialist without a model follows the Settings default, not the primary's model. `bot` is omitted outside Bot chats. In a project's Coordinator chat (or a chat branched from or set aside by one) the chat's Bot is the project's lead: `settings` and `effective` are the project's Coordinator model, which is the lead's Bot model, when it has one, and `bot` is `{"scope": "project", "project_id", "project_model", "bot_id", "bot_model", "task_model", "follows_default"}` with `project_model` `null` while the chat follows the Settings default.

Errors:

- `404` session not found
- `500` the settings could not be read

Events: none.

### PUT /v1/sessions/{id}/settings

Auth: any key
Effect: Saves this lane's model. The choice is what a later turn uses when that turn does not name a model. A turn already running is left as it is. Saving the choice that is already stored publishes nothing. The title is kept.

Path: `id` session id or lane handle.

Request:

```json
{
  "provider_id": "example-provider",
  "model": "example-model",
  "reasoning_effort": "",
  "speed": ""
}
```

- `provider_id` and `model` (strings) are required and must name a model that is available now; in a Bot chat both `""` clear the target instead (below).
- `reasoning_effort` and `speed` (strings, optional). A non-empty `reasoning_effort` must be one of that model's `reasoning_efforts` (`GET /v1/models`); for a provider model those are the levels its model list reported, sent as Chat Completions `reasoning_effort` or Responses `reasoning.effort`, and `""` sends none. `speed` must be empty for a provider model. For an external agent, `speed` of `""` or `default` is always accepted; any other value must be one of that model's service tier ids.
- `target` (string, optional) applies only in a pinned Bot chat (the main chat, a channel's current chat, a Project's current Coordinator and their lanes; since #2198 a chat `/new` set aside, a side or parallel chat has its own setting like any conversation; since #2477 a side or parallel chat of no Bot chat is a plain conversation, and a chat `/new` set aside stays its Bot's, #2481): it always changes the chat's own Bot (in a project's Coordinator chat, the project's lead), never another Bot. `"bot"` (default) sets that Bot's model, which every chat of that Bot uses from its next turn; `"bot"` with `provider_id` and `model` both `""` clears it and its reasoning effort, so the Bot follows the Settings default. `"task"` sets only the Bot's task model, and `"task"` with both `""` clears it (tasks follow the Bot's model). In a project's Coordinator chat the default is `"project"`: it sets that project's Coordinator model, the lead's Bot model (both `""` clear it, so its Coordinator chats follow the Settings default). A cleared choice with a non-empty `reasoning_effort`, or only one of `provider_id` and `model`, is `400`. Outside Bot chats it is ignored.
- The body is at most 4096 bytes. Other fields are ignored.

An ordinary main-lane conversation may switch across harnesses (`Native ↔ External` and `External A → External B`): saving a model on another harness updates only the saved setting (`active_executor` stays unchanged and no divider or binding change occurs until the next turn is sent, so switching back before sending has no side effects). A Bot conversation cannot be pointed at an external agent (`400`), a branch lane cannot use an external agent (`400`), and a non-administrator key requires the agent's "Allow non-administrators" setting (`403`).

Response: `200`, the same object as `GET /v1/sessions/{id}/settings`, including the saved choice.

Errors:

- `404` session not found
- `400` invalid json
- `400` `target must be "bot" or "task" (or "project" in a Project's Coordinator chat)`
- `400` provider_id and model are required
- `400` reasoning_effort needs a model
- `400` unknown or unavailable model
- `400` speed currently requires an external agent model
- `400` unsupported reasoning_effort for this model
- `400` unsupported speed for this model
- `400` Bot conversations run on a configured provider, not an external agent
- `400` `{Label} cannot run in a branch of a conversation`
- `403` `Ask an administrator to turn on "Allow non-administrators" for {Label} in Settings → External agents.`
- `500` the agent binding or the settings could not be read or saved

Events: `session.settings` when the saved choice changes; in a Bot chat, for every Bot chat when the Bot model changes, and `bot.changed`.

### GET /v1/sessions/{id}/usage

Auth: any key
Effect: Returns one conversation's token totals and output speed, broken down by the model that answered, computed from its usage records (the same rows as `GET /v1/usage`). A lane handle covers only that lane's rows; a conversation id covers only the main conversation.

Path: `id` session id or lane handle. An unknown id or a conversation that does not exist is `404`.

Request: no body.

Response: `200`

```json
{
  "session_id": "2026-10-17T10-00-00_…",
  "totals": {
    "input_tokens": 41000, "output_tokens": 6900, "cache_read_tokens": 32000, "cache_write_tokens": 0,
    "cost_usd": null, "calls": 19, "timed_calls": 17, "speed_tps": 66.1, "first_token_median_ms": 1100, "first_token_p90_ms": 2600
  },
  "models": [
    {"provider_id": "volc", "model": "glm-5", "purpose": "chat", "fallback": false, "calls": 14, "timed_calls": 13, "output_tokens": 5600, "speed_tps": 81.3, "first_token_median_ms": 1100},
    {"provider_id": "deepseek", "model": "deepseek-v4", "purpose": "chat", "fallback": true, "calls": 3, "timed_calls": 3, "output_tokens": 900, "speed_tps": 40.2, "first_token_median_ms": 2300},
    {"provider_id": "volc", "model": "glm-5-flash", "purpose": "compaction", "fallback": false, "calls": 2, "timed_calls": 0, "output_tokens": 400, "speed_tps": null, "first_token_median_ms": null}
  ],
  "agent": null
}
```

An external-agent conversation (Codex, Grok, Claude):

```json
{
  "session_id": "…",
  "totals": {"input_tokens": 52000, "output_tokens": 6900, "cache_read_tokens": 40000, "cache_write_tokens": 0, "cost_usd": 0.09, "calls": 0, "timed_calls": 0, "speed_tps": null, "first_token_median_ms": null, "first_token_p90_ms": null},
  "models": [],
  "agent": {"executor": "claude", "turns": 7, "timed_turns": 7, "output_tokens": 6900, "speed_tps": 22.4, "speed_basis": "api_duration"}
}
```

- A model call is **timed** when it has a first-token time, finished after it, and its usage was reported with output tokens. `speed_tps` is Σ output tokens of timed calls ÷ Σ (stream end − first token) of those calls in seconds, to one decimal; never an average of per-call speeds. `first_token_median_ms` is the median of (first token − request sent) over timed calls; `totals.first_token_p90_ms` its nearest-rank 90th percentile (the smallest value with at least 90% of timed calls at or below it), as in `GET /v1/usage`'s summary. They are `null` when `timed_calls` is 0, never 0. Untimed calls count in `calls` only.
- `totals` token counts and `cost_usd` cover every row, external-agent turns included. `calls`, `timed_calls`, `speed_tps`, `first_token_median_ms` and `first_token_p90_ms` cover Core's own model calls only. `cost_usd` is `null` when no row carried a cost (Core does not price its own requests; external agents report their own estimate).
- `models` has one row per provider, model, purpose and `fallback` (true when a model of the fallback chain served the call in place of the conversation's model). `purpose` is `chat` for the conversation's own turns; anything else (`compaction`, `memory_review`, a plugin's purpose) is background work on the conversation's behalf. `chat` rows come first, then by `output_tokens` descending. External-agent turns are not listed here.
- `agent` is `null` unless the conversation is bound to an external agent or has turns from one; a bound conversation before its first turn has zero counts. External agents only report per-turn durations, so a turn counts toward `speed_tps` (`timed_turns`) when its usage was reported and it has a duration. `speed_basis` is `api_duration` when every such turn carried the agent's own time in model requests (Claude), else `turn_wall_clock`, the turn's wall-clock time including tools. `speed_tps` is `null` when no turn counts.

Errors:

- `404` session not found
- `500` cannot read usage records
- `500` a binding cannot be read

Events: none. Refetch after a run's `usage` frames or `session.agent_usage`.

### GET /v1/sessions/{id}/runs

A conversation's recent runs with an ordered timeline each, for the Run analysis page. One request covers a page of runs; nothing else needs fetching per run. A side chat's handle lists only that lane's runs; a child conversation's runs are in the child conversation.

Query: `limit` (1–20, default 10), `before` (a `run_id` from a previous page: older runs only).

```json
{
  "session_id": "…",
  "runs": [{
    "run_id": "task_…", "executor": "agent", "source": "user",
    "prompt": "Run the usage tests and check for regressions",
    "started_at": "2026-11-21T10:00:00Z", "finished_at": "2026-11-21T10:01:12Z",
    "outcome": "completed", "stop_reason": "", "code": "", "duration_ms": 72000,
    "resumed": [{"at": "2026-11-21T10:00:40Z", "cause": "restart"}],
    "truncated": false,
    "spans": [
      {"kind": "model", "start": "…", "end": "…", "step": 1, "usage_id": "…", "request_id": "task_….s1", "attempt": 1, "provider_id": "volc", "model": "glm-5", "purpose": "chat", "first_token_at": "…", "usage_state": "reported", "output_tokens": 412, "status": "completed"},
      {"kind": "approval", "start": "…", "end": "…", "step": 1, "call_id": "call_1", "name": "exec_command", "approval_id": "…", "status": "approved"},
      {"kind": "tool", "start": "…", "end": "…", "step": 1, "attempt": 1, "call_id": "call_1", "name": "exec_command", "title": "go test ./internal/usage", "status": "ok"},
      {"kind": "child", "start": "…", "end": "…", "step": 2, "call_id": "call_2", "name": "helper", "child_session_id": "…", "child_task_id": "…", "status": "completed"}
    ],
    "breakdown": {
      "total_wall_ms": 72000,
      "buckets": {
        "model_ok": {"wall_ms": 18400, "cumulative_ms": 18400},
        "model_failed_or_retry": {"wall_ms": 0, "cumulative_ms": 0},
        "tool_ok": {"wall_ms": 9200, "cumulative_ms": 12400},
        "tool_error_or_interrupted": {"wall_ms": 0, "cumulative_ms": 0},
        "compaction": {"wall_ms": 0, "cumulative_ms": 0},
        "approval_wait": {"wall_ms": 4100, "cumulative_ms": 4100},
        "child": {"wall_ms": 26000, "cumulative_ms": 26000},
        "other": {"wall_ms": 0, "cumulative_ms": 0}
      },
      "friction": {
        "model_calls": 2, "model_retries": 0, "model_fallbacks": 0, "model_failures": 0,
        "tool_calls": 2, "tool_errors": 0, "tool_interrupted": 0,
        "compactions": 0, "truncations": 0, "approval_waits": 1
      },
      "tools": [
        {"name": "exec_command", "calls": 2, "errors": 0, "interrupted": 0, "cumulative_ms": 12400}
      ]
    }
  }],
  "next_before": "task_…"
}
```

- `runs` are newest first. `next_before` is the `before` of the next page, `null` on the last.
- `prompt` is a single-line excerpt (at most 240 characters, whitespace collapsed, secret-like values `[redacted]`, `<session_references>` wrappers excluded) of the user message that triggered the run; omitted when empty or when the run was started by an internal or system message.
- `outcome` is `completed`, `failed`, `aborted`, `declined`, or `running` while the run has no finish record (also a run Core stopped in, until the next run closes it). `executor` is `agent` for Core's own loop, else the external agent's name. `resumed` lists continuations after a restart, a manual Continue or a parent's resume.
- `spans` are sorted by `start`. `end` is `null` while open; once the run has finished every span has an `end` (a span still open then ends at `finished_at`), so a finished run's timeline does not change over time. `step` is the run's step (1-based) where known. Kinds:
  - `model`: one model request attempt, from the usage records: retries and fallbacks of a step share `request_id` and `step`, with `attempt` and `fallback_from`; `failed_request` names the raw entry of a failed attempt ([below](#get-v1sessionsidfailed-requestsentry)); `output_tokens` is absent when no usage arrived. `status` is the usage status.
  - `compaction`, `background` (other purposes, such as plugin requests; `purpose` names it) and `memory_review` (tied to its triggering `run_id`; older records without a matching run id fall back to the newest run that started at or before the review): model requests of the same shape. Background post-run requests such as recap or memory review can finish past `finished_at`.
  - `agent_turn`: one external-agent turn (its usage record; internal external-CLI tool timings are not exposed).
  - `tool`: one tool admission: `start` when it began to run (after any approval), `end` when its result was stored. `status` is `ok`, `error`, `running`, or `interrupted` (an attempt Core stopped in, or the run ended without its result). `title` is a short label from its first argument among path, pattern, query, command, URL or name: one line, at most 80 characters, secret-like values `[redacted]`. Arguments and outputs are never included.
  - `approval`: a wait for a decision: `start` when it was asked, `end` when decided; `status` is the approval's (`approved`, `rejected`, `denied`, `expired`, `cancelled`, `pending`); `resolver` names a decider other than a person.
  - `child`: a subagent or external-agent child dispatched by `call_id` in `step`, from its dispatch to the end of the child's own run (read from the child conversation; a child the parent did not wait for may end after the parent's run). `status` is `completed`, `failed` or `interrupted` (its run was stopped, or no end of it was recorded and the parent's run ended), or the outcome its delivery recorded; `running` while the child's run is open, which after the parent's run ended keeps `end` at `finished_at`.
- A run has at most 400 spans; `truncated` is `true` when more were left out.
- `breakdown` is derived from the run's full pre-truncation span list (and saved truncation checkpoints in `checkpoints.jsonl`) without writing any extra log:
  - `total_wall_ms` is the run's wall duration (`finished_at - started_at` when finished, or elapsed time up to now while running).
  - `buckets` splits spans into objective categories: `model_ok` (`model` spans that succeeded or are running without failure), `model_failed_or_retry` (`model` spans with `status` `failed`, `interrupted`, `cancelled`, or non-empty `failed_request`), `tool_ok` (`tool` spans with `status` `ok` or `running`), `tool_error_or_interrupted` (`tool` spans with `status` `error` or `interrupted`), `compaction`, `approval_wait`, `child`, and `other` (`background`, `memory_review`, `agent_turn`). Each bucket reports `wall_ms` (merged interval union clamped to the run's wall window, so `wall_ms <= total_wall_ms`) and `cumulative_ms` (sum of full span durations in the bucket, preserving parallel tool/child effort and post-run background time).
  - `friction` counts factual events: `model_calls`, `model_retries` (`attempt > 1`), `model_fallbacks` (`fallback_from != ""`), `model_failures` (`status == "failed"`), `tool_calls`, `tool_errors`, `tool_interrupted`, `compactions`, `truncations` (saved truncation checkpoints attributed to the run), and `approval_waits`.
  - `tools` aggregates per-tool `{name, calls, errors, interrupted, cumulative_ms}`, sorted by `cumulative_ms` descending then `name` ascending, capped at 20.
- Older runs: requests recorded before Gyres kept call timing have no `first_token_at` or `step`. Runs converted from receipts written before the operation log have no tool or child spans. External-agent runs have their turns only, not the agent's own tool calls. A compaction a hook supplied sent no request and has no span.

Errors: `400` invalid `limit`, `404` session not found or `before` is not one of its runs, `500` a record file cannot be read.

Events: none. Refetch after the run's `result` or `session.*` events.

### GET /v1/sessions/{id}/failed-requests/{entry}

Administrators only. One kept raw failed model request of the conversation: `entry` is a usage record's `failed_request` (`GET /v1/usage` rows). Core keeps the newest 20 per conversation (16 MiB at most), so an older entry may be gone. A side chat's handle reads only its own lane's entries.

```json
{
  "version": 1, "id": "…", "at": "2026-11-21T10:00:05Z",
  "session_id": "…", "run_id": "…", "request_id": "….s3", "step": 3, "attempt": 2, "usage_id": "…",
  "purpose": "chat", "provider": "volc", "format": "chat_completions", "endpoint": "https://example.com/v1/chat/completions", "model": "glm-5",
  "request": {"model": "glm-5", "messages": []}, "request_bytes": 48210,
  "status": 429, "headers": {"retry-after": "3"}, "response_body": "{\"error\":…}", "error": "429 Too Many Requests"
}
```

- `request` is the body as sent when it was valid JSON within 4 MiB; otherwise `request_text` holds its first bytes and `request_truncated` is `true`. `response_body` keeps at most 64 KiB.
- Never present: request headers (authorization), response headers that may carry credentials or session state, endpoint user info and credential-like query values. Values matching the secret rules of [privacy masking](../../docs/privacy-masking.md) anywhere in the request, response body, error or headers read `[redacted]`. Other conversation content is returned as it was sent.

Errors: `403` not an administrator, `404` session or entry not found, `500` the file cannot be read.

Events: none.

### GET /v1/sessions/{id}/workspace

Auth: any key
Effect: Returns the conversation's workspace. A lane handle returns the same binding as the session id. No binding is JSON `null`, not an empty object.

Path: `id` session id or lane handle.

Request: no body.

Response: `200`

```json
null
```

When a workspace is bound, the body is the workspace view above.

Errors:

- `404` session not found
- `500` the workspace could not be read

Events: none.

### PUT /v1/sessions/{id}/workspace

Auth: any key
Effect: Binds or replaces the conversation's workspace, shared by every lane. An external agent refuses the change before the missing-conversation check. The change is refused while a lane of the conversation is running or still has a task.

Path: `id` session id or lane handle.

Request:

```json
{ "project_id": "demo", "cwd": "/projects/demo", "name": "Layout", "worktree": false }
```

The body is at most 65536 bytes. Other fields are ignored.

- `project_id` and `cwd` both empty keeps the existing scratch workspace, or allocates a new one named from `name`.
- `project_id` empty and `cwd` set binds that absolute directory. It must exist, be a directory, and be listable. `kind` becomes `project`, `roots` is that directory, and there is no `project_id`.
- `project_id` set must name a project. `cwd` empty follows the project's primary (`follow_primary` true). A `cwd` must be inside a project directory or inside a linked git worktree sharing the same git repository as one of the project's folders (which binds the conversation to that worktree while keeping project inheritance). A project with no folders uses its library. A directory that cannot be used is `400`.
- `worktree` (boolean, optional): when true, provisions a new Core-managed git worktree and branch for the conversation off optional `base_ref` (defaults to the repository's current branch or `HEAD`) using optional `branch` (branch name or slug hint, defaults to `gyres/<slug>` derived from `name`). Refused (`400`) for folderless projects, non-git directories, or invalid refs.

Response: `200`, the workspace view.

Errors:

- `409` `{Label} owns this conversation history and workspace; start a new conversation to change them`
- `404` session not found
- `409` stop the current turn before changing workspace
- `409` a Project's Coordinator chat stays in its Project
- `400` invalid workspace (body is not the object above, or is larger than 65536 bytes)
- `400` the directory or project cannot be bound (`project not found`, `current directory must be inside a project directory`, `invalid project cwd "..."`, `use an absolute directory path on the Core host`, or the library or conversation directory could not be created)

Events: none.

### GET /v1/sessions/{id}/context

Auth: any key
Effect: Returns the epoch of the conversation's built context, shared by every lane. An empty string means no context has been built. An external agent that owns the conversation refuses the read. A failure reading the binding does not.

Path: `id` session id or lane handle.

Request: no body.

Response: `200`

```json
{ "epoch": "" }
```

After a build, `epoch` is a UUID.

Errors:

- `404` session not found
- `409` `{Label} owns its conversation context`

Events: none.

### GET /v1/sessions/{id}/context/status

Auth: any key
Effect: Returns a fast local estimate of the conversation's current context occupancy, resolved compaction threshold, and whether manual rotation or compaction is currently available. Makes no model call and does not build a context.

Path: `id` session id or lane handle.

Request: no body.

Response: `200`

```json
{
  "mode": "window",
  "tokens_estimated": 42000,
  "threshold_tokens": 128000,
  "context_window": 200000,
  "threshold_percent": 80,
  "threshold_max_tokens": 128000,
  "has_checkpoint": false,
  "can_compact": true,
  "idle": true
}
```

- `mode` is `window` or `summary`.
- `threshold_tokens` and `context_window` are `0` when the conversation's model has no known context window.
- `threshold_max_tokens` is `0` when no token cap is configured.
- `can_compact` is `true` when `idle` is `true` and at least one uncovered non-notice conversation message exists after the active checkpoint or harness-switch boundary.

Errors:

- `404` session not found
- `409` `{Label} owns its conversation context`
- `500` context mode, settings, or transcript could not be read

Events: none.

### POST /v1/sessions/{id}/context/compact

Auth: any key
Effect: Runs an explicit manual context rotation (`window` mode) or compaction (`summary` mode) on an idle conversation, persists a display-only `contextRotation` timeline divider row, and returns the resulting checkpoint metadata and handoff text. In `window` mode, all uncovered completed messages are archived so the fresh window starts with only the handoff until the next turn.

Path: `id` session id or lane handle.

Request: optional JSON body (at most 8192 bytes).

```json
{
  "mode": "window",
  "focus": "Keep exact file paths and test commands"
}
```

- `mode` (string, optional) overrides the mode for this compaction: `summary` or `window`. When omitted, uses the conversation's stored mode.
- `focus` (string, optional) adds a concise focus directive to the compaction prompt (capped at 1000 runes).

Response: `200`

```json
{
  "ok": true,
  "mode": "window",
  "archived_messages": 14,
  "boundary_id": "msg_abc123",
  "tokens_before": 42000,
  "tokens_after": 1200,
  "summary_source": "model",
  "handoff": "## Objective\n..."
}
```

Errors:

- `400` invalid json, `mode must be summary or window`, `no new messages to compact`, or missing model/workspace configuration
- `404` session not found
- `409` `{Label} owns its conversation context`, or `stop or finish the current task before rotating context`
- `502` model compaction failed (previous checkpoint left intact)
- `500` checkpoint or divider could not be persisted

Events: `session.messages` on the conversation when the divider row is appended.

### POST /v1/sessions/{id}/context/reload

Auth: any key
Effect: Rebuilds the conversation's context when `expected_epoch` is still current, and returns the new epoch. The check and the build cover every lane. An empty `expected_epoch` matches a conversation whose context has not been built. An external agent that owns the conversation is refused before the body is read. A failure reading the binding does not refuse the route.

Path: `id` session id or lane handle.

Request:

```json
{ "expected_epoch": "" }
```

- `expected_epoch` (string) is required, including `""`. Missing, `null`, or a non-string is rejected. The body is at most 4096 bytes.

Response: `200`

```json
{ "epoch": "3f2a1b0c-4d5e-6789-abcd-ef0123456789" }
```

Errors:

- `404` session not found
- `409` `{Label} owns its conversation context`
- `400` expected_epoch is required
- `409` stop or finish the current task before reloading context
- `400` the workspace could not be resolved (the error text)
- `409` context changed; reload its state and try again
- `500` the context could not be built

Events: none.

### GET /v1/sessions/{id}/context-mode

Auth: any key
Effect: Returns the conversation's context mode, one value for every lane: the latest stored selection, or `summary` when none has been stored. A turn already running keeps the mode it started with.

Path: `id` session id or lane handle.

Request: no body.

Response: `200`

```json
{ "mode": "summary" }
```

`mode` is `summary` or `window`.

Errors:

- `404` session not found
- `500` invalid stored context mode

Events: none.

### PUT /v1/sessions/{id}/context-mode

Auth: any key
Effect: Stores `summary` or `window` for the whole conversation. The missing-conversation check comes before the external-agent check. A turn already running keeps the mode it started with; the new mode applies to a later turn.

Path: `id` session id or lane handle.

Request:

```json
{ "mode": "window" }
```

- `mode` (string) must be exactly `summary` or `window`. The body is at most 1024 bytes. Other fields are ignored.

Response: `200`

```json
{ "mode": "window" }
```

Errors:

- `404` session not found
- `409` `{Label} owns this conversation history and workspace; start a new conversation to change them`
- `400` mode must be summary or window
- `500` the mode could not be stored or read back

Events: none.

### GET /v1/sessions/{id}/artifacts

Auth: any key
Effect: Returns the files `stage_artifact` (or legacy `show_artifact`) staged beside the conversation ([Artifacts](../../docs/artifacts.md)), oldest first. The last one is `current`. A lane handle reads its main conversation's list.

Path: `id` session id or lane handle.

Request: no body.

Response: `200`

```json
{
  "artifacts": [
    { "path": "/Users/me/.gyres/workspaces/c1/outputs/page.html", "title": "Orbit", "shown_at": "2026-11-03T12:20:00.000Z" }
  ],
  "current": { "path": "/Users/me/.gyres/workspaces/c1/outputs/page.html", "title": "Orbit", "shown_at": "2026-11-03T12:20:00.000Z" }
}
```

Without artifacts, `artifacts` is `[]` and `current` is `null`.

Errors:

- `404` session not found

Events: `session.artifacts` is sent when the tool changes the list.

### GET /v1/sessions/{id}/artifacts/versions

Auth: any key
Effect: Lists the past states Core kept of one recorded artifact ([Artifact versions](../../docs/artifacts.md#versions)), newest first. The current file is not a version.

Path: `id` session id or lane handle.

Query: `path` absolute Core-host path; after symlinks a regular file inside the conversation's workspace roots (the `POST /v1/sessions/{id}/preview` rule) that is in the conversation's artifacts.

Response: `200`

```json
{
  "path": "/Users/me/.gyres/workspaces/c1/outputs/page.html",
  "versions": [
    { "n": 2, "time": "2026-11-03T12:31:05Z", "source": "manual", "size": 1830, "path": "/Users/me/.gyres/workspaces/c1/outputs/.versions/page.html/2-20261103T123105Z.html" },
    { "n": 1, "time": "2026-11-03T12:22:40Z", "source": "agent", "size": 1702, "path": "/Users/me/.gyres/workspaces/c1/outputs/.versions/page.html/1-20261103T122240Z.html" }
  ]
}
```

`source` is `agent` (the agent's output after a `write`/`edit`, or the file when first shown), `manual` (changed outside the agent's writes, found before the next agent write or restore) or `restore` (the state a restore wrote). A version's `path` previews with `POST /v1/sessions/{id}/preview` like any workspace file.

Errors:

- `400` `path` missing, outside the workspace or not a regular file
- `404` session not found, workspace unavailable, or not an artifact of this conversation
- `500` the versions index could not be read

Events: none.

### POST /v1/sessions/{id}/artifacts/restore

Auth: any key
Effect: Keeps the artifact's current state as a `manual` version when it changed since the last agent write or restore, copies version `n` over the file, then keeps the result as a `restore` version.

Path: `id` session id or lane handle.

Request:

```json
{ "path": "/Users/me/.gyres/workspaces/c1/outputs/page.html", "n": 1 }
```

Response: `200`, the same body as `GET /v1/sessions/{id}/artifacts/versions` after the restore.

Errors:

- `400` invalid body, or `path` outside the workspace or not a regular file
- `404` session not found, not an artifact of this conversation, or no version `n`
- `500` the snapshot or the copy failed

Events: `session.artifacts`.

### GET /v1/sessions/{id}/recap

Auth: any key
Effect: Returns this lane's recap while the recap plugin is on and the recap's transcript size still equals `transcript_size` from the transcript route. Otherwise `recap` is `null`. A lane handle reads that lane's recap.

Path: `id` session id or lane handle.

Request: no body.

Response: `200`

```json
{
  "recap": {
    "text": "The layout is sketched.",
    "next": "Add the empty state.",
    "created_at": "2026-10-14T12:20:00.000Z"
  }
}
```

```json
{ "recap": null }
```

`text` is the recap. `next` is the suggested next message and may be `""`. `created_at` is when it was stored. `transcript_size` is not included.

Errors:

- `404` session not found
- `500` the recap could not be read

Events: none.

### PUT /v1/sessions/{id}/recap

Auth: admin
Effect: Stores this lane's recap. An ordinary key is refused before the conversation is looked up. `text` and `next` are trimmed, then clipped to 400 and 200 Unicode code points; a clipped value ends with `…`. `if_transcript_size` must equal the transcript route's current `transcript_size`, including `0` for an empty transcript. The recap can be stored while the recap plugin is off; `GET` then still returns `null` until the plugin is on. `created_at` is set when the recap is stored.

Path: `id` session id or lane handle.

Request:

```json
{
  "text": "The layout is sketched.",
  "next": "Add the empty state.",
  "if_transcript_size": 4096
}
```

- `text` (string) is required and must not be blank after trimming.
- `next` (string, optional) is the suggested next message.
- `if_transcript_size` (integer) is required.
- The body is one object of at most 65536 bytes and may contain only these fields. An unknown field is rejected with the same status as a missing `text`.

Response: `200`

```json
{ "ok": true }
```

Errors:

- `403` administrator key required
- `400` text and if_transcript_size are required
- `404` session not found
- `409` transcript changed
- `500` the recap could not be saved

Events: `session.recap`

### GET /v1/sessions/{id}/ledger

Auth: any key
Effect: Returns the active folded Fact Ledger entries for this conversation and lane, together with whether the Fact Ledger plugin is currently enabled, the conversation's Project id (when bound to a registered project), and the bound Project list Thread item (when linked via `PUT /v1/sessions/{id}/ledger/thread` and the item still exists in `list.json`). When bound to a Project Thread item, entries are read and folded from `<data>/projects/<project_id>/ledger/<item_id>.jsonl`, checking each anchored entry's `(origin_session_id, anchor_message_id)` against its origin session's active lane path when that session still exists (keeping settled facts from deleted sessions). Otherwise entries are folded from the conversation's local ledger, where anchored entries stay only while their anchor remains on the lane's active path and owner-pinned entries belong to their lane. Superseded entries are omitted. Nothing is changed.

Path: `id` session id or lane handle.

Query:

- `lane` (string, optional): lane identifier (`main` or a side lane id). When `id` is already a lane handle, `lane` must match it if supplied.

Request: no body.

Response: `200`

```json
{
  "enabled": true,
  "project_id": "3f2a1c0e-6b7d-4e18-9c0a-1b2d3e4f5a6b",
  "thread": {
    "id": "li_0123456789abcdef",
    "key": "GYR-12",
    "title": "Auth refactor"
  },
  "entries": [
    {
      "id": "f-0123456789ab",
      "ts": "2026-10-14T12:20:00Z",
      "kind": "decision",
      "text": "Use append-only JSONL files",
      "source": "owner"
    },
    {
      "id": "f-abcdef012345",
      "ts": "2026-10-14T12:25:00Z",
      "kind": "evidence",
      "text": "Race test suite passed",
      "source": "compact",
      "anchor_message_id": "msg_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
      "origin_session_id": "2026-10-14T12-04-05_3f2a1b0c-4d5e-6789-abcd-ef0123456789",
      "head": "f782ccf"
    }
  ]
}
```

- `enabled` (boolean): whether the Fact Ledger plugin is active.
- `project_id` (string, omitted when the conversation is not bound to a registered project): the bound project id.
- `thread` (object or `null`): `{id, key, title}` of the bound Project list item when linked and still present in the project's list; `null` otherwise (including when the item was deleted from the list, in which case reads and writes transparently fall back to the conversation's local ledger).
- `entries` (array): active entries in chronological order (always an array, `[]` when empty). Each entry carries `id`, `ts` (UTC RFC 3339), `kind` (`decision`, `dead_end`, or `evidence`), `text`, `source` (`owner`, `ask`, `compact`, or `agent`), and optional `lane` (omitted for main and Thread ledgers), `because`, `anchor_message_id` (omitted on owner-pinned entries), `origin_session_id` (session or lane handle that recorded an anchored Thread entry), and `head` (short lowercase hex Git commit SHA, 7 to 40 hex chars, on `evidence` entries when recorded).

Errors:

- `400` invalid lane or lane mismatch with session handle
- `404` session not found
- `500` the ledger could not be read

Events: none.

### POST /v1/sessions/{id}/ledger

Auth: any key
Effect: Appends a new owner-pinned Fact Ledger entry (`source: "owner"`, no message anchor) to the bound Project Thread ledger (when linked to an existing project list item) or the conversation's local ledger so it persists across message edits and future window rotations until dismissed. When `kind` is `evidence` and `head` is omitted, Core records the workspace repository's short Git `HEAD` SHA best-effort.

Path: `id` session id or lane handle.

Query:

- `lane` (string, optional): lane identifier used when the request body omits `lane`.

Request: JSON object (at most 16384 bytes).

```json
{
  "kind": "evidence",
  "text": "Race suite green after lock fix",
  "because": "Verified with -race",
  "head": "f782ccf"
}
```

- `kind` (string, required): `decision`, `dead_end`, or `evidence`.
- `text` (string, required): 1 to 1000 Unicode code points after trimming.
- `because` (string, optional): premise or cause, at most 1000 Unicode code points after trimming.
- `head` (string, optional): 7 to 40 character hex Git commit SHA (valid on `evidence` entries only; leading `@` stripped).
- `lane` (string, optional): lane identifier; must match `id` when `id` is a lane handle.

Response: `201`, the appended entry object.

Errors:

- `400` invalid json, invalid lane, invalid kind, blank text, text/because over 1000 characters, or invalid `head`
- `404` session not found
- `500` the ledger entry could not be saved

Events: `project_list.changed` when the conversation is bound to a Project Thread item; none otherwise.

### DELETE /v1/sessions/{id}/ledger/{entry_id}

Auth: any key
Effect: Dismisses an active Fact Ledger entry by appending an owner-authored supersede record targeting `entry_id` to the bound Project Thread ledger (when linked) or the conversation's local ledger. The append-only ledger file is never rewritten.

Path:

- `id`: session id or lane handle.
- `entry_id`: identifier of an active entry returned by `GET /v1/sessions/{id}/ledger`.

Query:

- `lane` (string, optional): lane identifier; must match `id` when `id` is a lane handle.

Request: no body.

Response: `204` with no body.

Errors:

- `400` invalid lane or lane mismatch with session handle
- `404` session not found or ledger entry not found among active entries
- `500` the supersede record could not be saved

Events: `project_list.changed` when the conversation is bound to a Project Thread item; none otherwise.

### PUT /v1/sessions/{id}/ledger/thread

Auth: any key
Effect: Binds a Project conversation to one `project_list` item so it shares that item's Project Thread Fact Ledger (`<data>/projects/<project_id>/ledger/<item_id>.jsonl`). Promotes any active folded entries from the conversation's local ledger into the target Thread ledger (deduplicated by `(kind, normalizedText)` against active entries already in the Thread ledger, stamping `origin_session_id` onto anchored entries), links the conversation's base session id into the item's `links.session_ids` (if not already present and under the link limit), and stores `list_item_id` on the conversation's workspace binding. Newly bound conversations with zero prior assistant messages and no active checkpoint receive the Thread's folded `## Pinned Facts` once on turn 1 as an invisible `thread_ledger_seed` context record so turns 2..N keep a byte-identical prefix.

Path: `id` session id or lane handle.

Query:

- `lane` (string, optional): lane identifier; must match `id` when `id` is a lane handle.

Request: JSON object (at most 16384 bytes) specifying exactly one of `item` or `create_title`.

```json
{ "item": "GYR-12" }
```

```json
{ "create_title": "Auth refactor" }
```

- `item` (string, optional): existing list item `id` or key (any letter case) in the conversation's Project.
- `create_title` (string, optional): non-blank title (at most 200 characters) creating a new `in_progress` item in the conversation's Project list.

Response: `200`, the same shape as `GET /v1/sessions/{id}/ledger` (`{enabled, project_id, thread: {id, key, title}, entries}`).

Errors:

- `400` invalid json, invalid lane, both or neither of `item` and `create_title` supplied, or invalid title / list limits
- `404` session or list item not found
- `409` conversation is not bound to a registered project
- `500` the list, ledger, or workspace binding could not be saved

Events: `project_list.changed`.

### DELETE /v1/sessions/{id}/ledger/thread

Auth: any key
Effect: Clears `list_item_id` from the conversation's workspace binding so subsequent ledger reads, writes, and compactions use the conversation's local ledger again. Does not delete the Project Thread ledger file or remove the conversation from the list item's `links.session_ids` history.

Path: `id` session id or lane handle.

Query:

- `lane` (string, optional): lane identifier; must match `id` when `id` is a lane handle.

Request: no body.

Response: `204` with no body.

Errors:

- `400` invalid lane or lane mismatch with session handle
- `404` session not found
- `500` the workspace binding could not be updated

Events: none.

### GET /v1/sessions/{id}/browser

Auth: any key
Effect: Reports whether this conversation has an active managed browser session, its current control mode, any pending login handoff, any active assistant browser action, and an aggregated `tabs` list of all active managed browser slots in this conversation's family (the conversation itself plus any active child subagent browser sessions when `id` is a root conversation). When active, mints a short-lived capability WebSocket URL for streaming and interacting with each active tab. Never spawns a browser. Grants live in memory only: one hour, extended on each connection, at most 4096 (oldest evicted), revoked when the browser closes, and dropped when Core restarts. Sends `Cache-Control: no-store`.

Path: `id` session id or lane handle.

Request: no body.

Response: `200`

When no browser is active for this conversation (top-level `active` remains `false` even when child subagent browsers are listed in `tabs`):

```json
{
  "active": false,
  "mode": "idle",
  "tabs": []
}
```

When a browser is active:

```json
{
  "active": true,
  "mode": "waiting_login",
  "current_url": "https://example.com/login",
  "ws_url": "/v1/browser-stream/0123456789abcdef0123456789abcdef",
  "expires_at": "2026-10-14T13:00:00Z",
  "handoff": {
    "id": "0123456789abcdef0123456789abcdef",
    "reason": "Sign in to your account and complete two-factor verification.",
    "url": "https://example.com/login",
    "initial_url": "https://example.com/login",
    "requested_at": "2026-10-14T12:00:00Z"
  },
  "tabs": [
    {
      "session_id": "2026-10-14T12-00-00_00000000-0000-0000-0000-000000000000",
      "is_self": true,
      "is_child": false,
      "label": "Main",
      "active": true,
      "current_url": "https://example.com/login",
      "ws_url": "/v1/browser-stream/0123456789abcdef0123456789abcdef",
      "expires_at": "2026-10-14T13:00:00Z",
      "mode": "waiting_login",
      "handoff": {
        "id": "0123456789abcdef0123456789abcdef",
        "reason": "Sign in to your account and complete two-factor verification.",
        "url": "https://example.com/login",
        "initial_url": "https://example.com/login",
        "requested_at": "2026-10-14T12:00:00Z"
      }
    }
  ]
}
```

- `mode` is `idle` (inactive, or active after a turn finished), `bot` (operated by the assistant; client pointer/keyboard/touch frames are dropped over the stream), `human` (manual control; idle reclamation and slot eviction are paused), or `waiting_login` (paused for a human sign-in or verification handoff; idle reclamation and slot eviction are paused).
- `current_url` is the latest observed page URL when known (omitted when empty). While `mode` is `waiting_login`, Core periodically observes URL changes and publishes `session.browser` only when the URL changes.
- `active_action` is present only while `mode` is `bot` and a browser tool call is currently executing (e.g. `open`, `click`, `fill`, `snapshot`, `read`, `scroll`, `press`, `screenshot`, `get_url`).
- `ws_url` is a Core-relative path for a WebSocket upgrade. The token is 32 lowercase hexadecimal characters.
- `expires_at` is one hour after this call, UTC.
- `handoff` is present only while `mode` is `waiting_login` (`url` is the requested URL when supplied; `initial_url` is the page URL captured when `waiting_login` began after any requested navigation; both are omitted when empty).
- `tabs` lists every active browser slot in this conversation's family (always an array; empty when none are active). Each entry carries `session_id`, `is_self`, `is_child`, `label` (`"Main"` for the root conversation, or the subagent's task name/title for a child), `active`, `mode`, `ws_url`, `expires_at`, and optional `current_url`, `handoff`, and `active_action`. Completed subagents' active browsers remain listed as `mode: "idle"` until closed by the user or reclaimed after the idle timeout. Control requests for a child tab target `POST /v1/sessions/{tab.session_id}/browser/control`.

Errors:

- `404` session not found
- `500` the token could not be generated

Events: `session.browser` is sent when the conversation's managed browser (or a child subagent's managed browser) opens, navigates, changes control mode, active action, or login handoff state, closes, or is reaped.

### POST /v1/sessions/{id}/browser/control

Auth: any key
Effect: Controls the conversation's managed browser: starts it manually in `human` mode, navigates or reloads while not under assistant control, switches between `bot` and `human` control, resolves or cancels a pending login handoff, or closes the browser. Persists browser login storage state on hand-back, continue, manual navigation, and close. Sends `Cache-Control: no-store`.

Path: `id` session id or lane handle.

Request: JSON object (at most 8192 bytes).

```json
{
  "action": "open",
  "url": "https://example.com"
}
```

- `action` (string, required):
  - `open`: starts the conversation's managed browser in `human` mode (with optional HTTP(S) `url`, or a blank page when omitted). Refused with `409` while `mode` is `bot`.
  - `navigate`: navigates the active browser to the required HTTP(S) `url`. Refused with `409` when inactive or while `mode` is `bot`.
  - `back`, `forward`, `reload`: navigates browser history or reloads the current page. Refused with `409` when inactive or while `mode` is `bot`.
  - `take_over`: transitions an active browser from `bot` or `idle` to `human`, immediately allowing interactive stream input.
  - `hand_back`: saves persistent storage state; resolves a pending login handoff when in `waiting_login`, otherwise returns from `human` to `bot` (if an assistant action is waiting) or `idle`.
  - `continue`: resolves a pending login handoff (optional `handoff_id` must match when provided), persists storage state, and returns control to the assistant.
  - `cancel`: cancels a pending login handoff (optional `handoff_id` must match when provided) and leaves the browser in `human` mode.
  - `close`: saves persistent storage state, cancels any pending handoff, and closes the conversation's browser.
- `url` (string, optional for `open`, required for `navigate`): must be an `http://` or `https://` URL.
- `handoff_id` (string, optional for `continue` and `cancel`): when provided, must match the active pending handoff id.

Response: `200`, the same object as `GET /v1/sessions/{id}/browser`.

Errors:

- `400` invalid json, unsupported action, or invalid non-HTTP(S) URL
- `404` session not found
- `409` browser is not active, browser is currently controlled by the assistant, or no matching login handoff is pending
- `503` managed browser is unavailable or could not be prepared
- `500` the browser operation failed

Events: `session.browser` is sent when the browser opens, changes mode or handoff state, or closes.

### GET /v1/browser-stream/{token}

Auth: none
Effect: Upgrades to a WebSocket proxying the live viewport stream and interactive mouse/keyboard input of the managed browser granted by `token`. No access key is required because browser WebSocket clients cannot attach an `Authorization` header; the 128-bit token in the path is the credential. Each connection extends the grant by one hour. While the session's control `mode` is `bot`, client `input_mouse`, `input_keyboard`, and `input_touch` frames are dropped by Core while `ack` and `config` messages continue flowing; interactive input is forwarded in `idle`, `human`, and `waiting_login`.

Path: `token` the 32-character token from `GET /v1/sessions/{id}/browser`.

Query:

- `maxFps` (integer, optional): maximum frames per second forwarded to the upstream stream, clamped to `1` through `30` (default `15`). Ack pacing is always enabled.

Request: WebSocket upgrade (`Upgrade: websocket`).

Response: `101 Switching Protocols` bidirectional JSON WebSocket relay carrying upstream frames (`status`, `tabs`, `url`, `frame`, `console`) and client messages (`ack`, `config`, `input_mouse`, `input_keyboard`, `input_touch`). Closes cleanly when either side disconnects or the browser session ends.

Errors:

- `404` unknown or expired token, the conversation is gone, or the browser session is no longer active on the granted stream port. Plain text `404 page not found`, not the JSON envelope.
- `502` `browser stream unavailable` when the local browser stream cannot be reached

Events: none.

### GET /v1/browser/cookie-sources

Auth: admin (first user only)
Effect: Lists browser profiles detected on Core's host that can be inspected for selective cookie import into the managed browser. Sends `Cache-Control: no-store`. Never returns filesystem paths or cookie values. Nothing is changed.

Request: none.

Response: `200`, JSON object.

```json
{
  "sources": [
    {
      "id": "chrome-a1b2c3d4e5f6",
      "browser": "chrome",
      "profile": "Personal",
      "label": "Chrome · Personal",
      "supported": true,
      "cookie_db_present": true
    }
  ]
}
```

- `browser` is one of `chrome`, `edge`, `brave`, `firefox`, `safari`.
- `supported` is `false` when the browser's cookie encryption cannot be decrypted on this host OS (for example Windows Chromium `app_bound_encryption` or Linux `chromium_unsupported_platform`), with `unsupported_reason` explaining why.
- `needs_permission` is `true` when the OS blocks reading the cookie store (for example macOS Safari without Full Disk Access), accompanied by `permission_hint`.
- `cookie_db_present` indicates whether a readable cookie database file was found for the profile.
- `install` (optional) identifies packaged Linux Firefox installations (`snap`, `flatpak`).

Errors:

- `403` caller is not an administrator of the first user

Events: none.

### GET /v1/browser/cookie-sources/{source}/sites

Auth: admin (first user only)
Effect: Reads the domain inventory (domain name and cookie count) of one host browser source from an isolated temporary copy of its cookie store. Sends `Cache-Control: no-store`. Never decrypts or returns raw cookie values. Nothing is changed.

Path: `source` a source `id` returned by `GET /v1/browser/cookie-sources`.

Request: none.

Response: `200`, JSON object.

```json
{
  "sites": [
    { "domain": "github.com", "count": 12 }
  ]
}
```

- `sites` is deduplicated by registrable domain and sorted lexicographically.

Errors:

- `400` invalid request or unsupported browser source (`app_bound_encryption`, `chromium_unsupported_platform`)
- `403` caller is not an administrator of the first user, or host OS permission is required (`full_disk_access_required`)
- `404` `source_not_found`
- `500` `database_unreadable` or `malformed_binarycookies`

Events: none.

### POST /v1/browser/import-cookies

Auth: admin (first user only)
Effect: Reads and decrypts cookies strictly for the requested domains inside Core (never returning raw cookie values over HTTP or logging them), merges them atomically into the managed browser's persistent storage state (`0600`) without wiping existing logins or origin storage, and reloads storage state into the active `session_id` browser when it is running and not in `bot` mode. Sends `Cache-Control: no-store`.

Request: JSON object (at most 65536 bytes).

```json
{
  "source": "chrome-a1b2c3d4e5f6",
  "domains": ["github.com", "linear.app"],
  "session_id": "20261014-120000-abcd1234"
}
```

- `source` (string, required): source `id` from `GET /v1/browser/cookie-sources`.
- `domains` (array of strings, required, non-empty): registrable domains or hosts whose cookies should be imported.
- `session_id` (string, optional): active conversation id whose running managed browser should reload the updated storage state (skipped when inactive or in `bot` mode).

Response: `200`, JSON object.

```json
{
  "imported": 12,
  "skipped": 2,
  "failed": 0,
  "reloaded": true
}
```

- `imported`: number of cookies merged into persistent browser storage state.
- `skipped`: number of matching cookies skipped (expired or empty name).
- `failed`: number of matching cookies that failed decryption.
- `reloaded`: `true` when storage state was reloaded into the running `session_id` browser.

Errors:

- `400` invalid request or unsupported source (`app_bound_encryption`, `chromium_unsupported_platform`)
- `403` caller is not an administrator of the first user, `full_disk_access_required`, or `keychain_denied`
- `404` `source_not_found` or `session not found` (when `session_id` is invalid or missing)
- `503` managed browser is unavailable
- `500` `keychain_failed`, `database_unreadable`, `malformed_binarycookies`, or persistence failure

Events: none.
