# Bot and chat channels

The Bot is one persistent assistant: a profile, a memory file, a main chat, optional side chats, one chat per connected channel kind, one Coordinator chat per project, and background tasks. These routes are how a frontend reads and changes that state. Ordinary conversations are a different list; a Bot chat (the main chat, a side chat, a channel chat, a project's Coordinator chat, a hidden task conversation, or a hidden worker's conversation) is omitted from it. Read chats and tasks from `GET /v1/bot`.

A successful body is `application/json`. An error body is `{"error":"<message>","failure":{"code":"core_request_failed","message":"<message>","http_status":<status>,"details":"<message>"}}`. Channel routes send `Cache-Control: no-store`.

`bot.changed` on `GET /v1/events` has no session id. Refetch `GET /v1/bot` after it, and `GET /v1/bot/memory` when the memory may have changed. It is sent when the profile, chat list, task list, supervision agenda, or memory changes, not when a read changes nothing.

## Profile

`GET /v1/bot` and `PUT /v1/bot` return the same object.

- `configured` (bool) is false until the first successful `PUT /v1/bot`, then stays true.
- `name` (string) is `Gyres Bot` until a save. A save stores the trimmed name.
- `description` (string) is built-in delegation guidance until the owner saves one. A stored description that is empty, or exactly `Your persistent local assistant.`, is filled with that guidance once, before any request. A save stores the trimmed description, including `""`, and a later empty save stays empty.
- `main_session_id` (string) is the current main chat, `""` while there is none. Saving the profile (`PUT /v1/bot`) creates it, and so does the first write that needs it (a side chat, a background task, a delivered result, a channel message). `GET /v1/bot` never creates it. Once `configured` is true there is always one. A main chat that was deleted or archived is replaced by a fresh one the same way; an archived one stays archived.
- `bot_provider_id` and `bot_model` (strings, always present) are the Bot model: the model of the main chat and each channel kind's current chat (including chats `/new` creates) and of the side chats branched from them. Both `""` means the Settings default, then the first model Core can use. Their own saved model is not used; `PUT /v1/sessions/{id}/settings` in one of them sets this pair. Any other conversation, a chat `/new` set aside included, runs on its own setting (see `unified_chats`). A project's Coordinator chats (with `project_id`) run on that project's Coordinator model, its lead Bot's Bot model (`coordinator_model` on the project), when set, else on the Settings default, never on this pair; `PUT /v1/sessions/{id}/settings` there changes the lead's models, and an empty choice clears them. An external-agent pair is ignored as if it were unset. The first Core start after Bot models were merged fills an empty pair once from the main chat's saved model, else from the old `channel_provider_id`/`channel_model`, which are then dropped.
- `bot_reasoning_effort` and `task_reasoning_effort` (strings, always present) are the reasoning effort of the Bot model and of the task model. `""` is the model's default (no effort is sent). A task without a task model takes the Bot model with its effort. The first Core start after efforts were added copies the main chat's saved effort to an empty `bot_reasoning_effort` once, when that saved setting names the Bot model.
- `task_provider_id` and `task_model` (strings, always present) choose the model for a new background task. Both `""` means the Bot model, then Core's default model resolution. A non-empty pair is pinned for every new task: the fallback chain is not used. A pair that names an external agent is ignored at task creation as if it were unset.
- `supervisor_provider_id`, `supervisor_model`, and `supervisor_reasoning_effort` (strings, always present on `/v1/bot`) choose an optional patrol model for the primary Bot's background supervisor turns. When unset (both provider and model `""`), the supervisor falls back to the Bot model, then the task model, then Core's default model. External-agent provider ids are refused on save and ignored if present.
- `system_prompt` (string) is the prompt every conversation that runs as the Bot receives (the pinned chats, the chats `/new` set aside and their lanes, and the supervisor; the current Coordinator appends its section). A plain conversation never gets it, configured or not (#2477, docs/bots.md "Plain conversations"). The string is a fixed introduction, then ` Your name is <name>.` when the name is non-empty, then a space and the description when that is non-empty, then a fixed style section. Memory is not part of this string.
- `chats` (array) is every Bot chat, oldest first. See Chats.
- `channel_chats` (object) maps a kind (`feishu`, `discord`) to the session id of the chat that kind talks to now. Kinds with no chat yet are absent. `{}` when none are bound.
- `chat_rotation` is always true (`POST /v1/bot/chats/{id}/new`). `side_chat_branches` is always false: static turn-branching via `from` on `POST /v1/bot/chats` has been replaced by companion side chats (`POST /v1/sessions` with `observes`), while historical branched side-chat lanes remain listed and usable.
- `unified_chats` is always true: every conversation is one kind (#2198) and `GET /v1/sessions?all=1` lists them with their role (see the sessions reference, "Unified list"). `chats` stays as before: every Bot chat record, unchanged, for older clients. A chat that holds no role has its own model setting: Core wrote the model it followed there when it lost its role, and a side or parallel chat opened now starts on the Settings default. A chat set aside by `/new` stays its Bot's chat, with the Bot prompt, Bot memory and dispatch tools (#2481, docs/bots.md "Earlier chats"); a side or parallel chat of no Bot chat is a plain conversation (#2477): none of them.
- `tasks` (array) is newest first. See Tasks.
- `projects` (array) is every registered project in the order of `GET /v1/projects`, for a project list next to the Bot's chats: `id`, `name`, `available` (the project's directories can be used now), `running` (one of its open chats, the current Coordinator chat or a project chat without `ended`, holds a live turn), and when set `folderless`, `archived`, `archived_at`, `bot_hidden`, `coordinator_session_id` (the current Coordinator chat, absent until `POST /v1/projects/{project}/coordinator` created it) and `run_state` (as for a chat: the Coordinator chat's when it is not `idle`, else the first open chat's that is not `idle`, else `idle`). `[]` when none are registered.
- `agenda` (array, read only) is the Bot's supervision agenda: open items first, then settled ones, each group most recently updated first. See Agenda. `[]` when empty.
- `agenda_error` (string) is present only when the stored agenda could not be read at start. `agenda` is then `[]` and the Bot cannot change the agenda until the file is repaired or removed and Core restarts. The rest of the profile is unaffected.
- `avatar` (object): the primary's avatar, as in the Bot list. Absent while the Bot list cannot be used.
- `tools_off` (array of strings, always present): the tool classes turned off for this Bot, as in the Bot list. Always `[]` for the primary, which cannot be restricted.
- `unseen` (string, always present): the primary's main chat's unseen result, as in the Bot list. `""` while it has none or there is no main chat yet.
- `last_message` (string) and `last_message_at` (string, UTC RFC3339): the newest visible user or assistant text of the primary's main chat, and when it was written, as in the Bot list. Both are absent while the main chat has no such message.

A session id is UTC time `YYYY-MM-DDTHH-MM-SS`, then `_`, then a UUID. Example: `2026-10-14T12-02-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b`.

External-agent provider ids, refused on `PUT /v1/bot`, are `local-codex`, `local-grok`, `local-pi`, `local-claude`, and `local-cursor`.

## Bot list

A Core has a list of Bots. The Bot every other section of this page describes is the **primary** Bot: it always exists, it is first in the list, and it cannot be deleted. `/v1/bot` and its sub-routes are the primary's. The other Bots are **specialists**: each has its own id, name, description (its persona), Bot model and task model, chats and memory file. A specialist's chats are omitted from `GET /v1/sessions` without `all=1` and from the archived list without `all=1`, as the primary's are; `GET /v1/sessions?all=1` lists them with `bot_id` and their role (see the sessions reference, "Unified list"), and `GET /v1/bots/{id}` keeps listing them in `chats`. `POST /v1/bot/chats/{id}/new` on a specialist's main chat gives the specialist a fresh main chat; the chat set aside stays the specialist's, `ended`, on the model it ran on as its own setting. Historical branched side chats remain listed in the specialist's `chats`, and `PATCH` and `DELETE /v1/bot/chats/{id}` still accept them. A plan may belong to a specialist (`bot_id`, see Schedules).

A conversation that is a specialist's chat runs as that specialist: its prompt is a fixed introduction naming the specialist, then a space and the description when non-empty, then the fixed style section; its context carries that specialist's memory, not the primary's, and the owner memory as every conversation does; it runs on the specialist's Bot model, and when that is unset on the Settings default (never on the primary's model: changing the primary's model moves no other Bot), and `PUT /v1/sessions/{id}/settings` there sets or clears the specialist's Bot model (with `target` `task`, its task model). It runs only on configured providers, never on an external agent. A specialist has no background tasks, agenda or supervisor of its own: those stay with the primary. A specialist may have channel apps of its own (see [Channels](#channels)); each talks to its own channel chat of that specialist. Its task model runs the tasks other Bots hand to it and, as a project's lead, the workers it starts.

**Project independence and directory access control.** Bots are independent of Projects (`project_id` and `project_directories` are no longer accepted on `POST /v1/bots` or `PUT /v1/bots/{id}`, returning `400`). Every Bot can discover Projects (`bot_radar`) and dispatch hidden Project workers (`bot_task`, unless `subagents` is in `tools_off`). File, shell, and worker dispatch access across directories and Projects is governed by `dir_policy` (`mode`: `"unrestricted"`, `"allowlist"`, or `"none"`; `allow_paths`; `deny_paths`, with `deny_paths` always taking highest precedence). See `POST /v1/bots/{id}/dir-policy/check` below. A call the policy refuses carries `details.dir_policy` in its tool result, and a path outside an allowlist can wait for the first user to add its directory ([directory requests](approvals.md#directory-requests)).

**Tasks handed to another Bot.** Any Bot whose `subagents` tool class is enabled can hand a background task to another Bot of the list. Such a task is one of `GET /v1/bot`'s `tasks` with `target_bot_id`. It runs in its own hidden conversation (`session_id`), never in the target's main chat, which stays as it was: with the target's prompt, memory, directory policy, and model (its task model, else its Bot model, else the Settings default), unattended. Its outcome is reported to the chat that handed it over; when that chat is gone, to the handing Bot's main chat, then to the primary's main chat. Core refuses a hand to the handing Bot itself, to a Bot already on the work's chain since the owner's message, past two hands per chain, and past three per turn.

**Bots the primary creates.** In a turn the owner sent in the primary's main chat, one of its side chats or one of its channel chats, the primary Bot can create a specialist and change any Bot's name, description, avatar, model and reasoning effort from the conversation (a model named in the conversation is matched against the configured providers' models; an ambiguous name is asked about, and "default" makes the Bot follow the Settings default), with the same rules as `POST /v1/bots` and `PUT /v1/bots/{id}` (a name another Bot has is refused). A request in the conversation that names a Bot by a name several Bots share is refused until the owner gives the Bot's id or renames one. A client sees such a change as it sees one made over HTTP: `bot.changed`, and `sessions.changed` for a new Bot's main chat. A new Bot's memory file may start with notes the primary handed over. Shortly after it is created, the new Bot usually posts a greeting as an assistant message in its main chat, which then is its `last_message`; Core sends `bot.changed` when that turn ends. The message that started the greeting is Core's and is not shown. Neither happens through a route, so there is nothing to call.

**Bots that rename themselves.** In a turn the owner sent in a specialist's own main chat, one of its side chats or one of its channel chats, that specialist can change its own name and avatar from the conversation, with the rules of `PUT /v1/bots/{id}`. It cannot change its description, models, directory policy, tool permissions or channels, nor another Bot. A client sees the change as one made over HTTP: `bot.changed`.

**Tool permissions.** A specialist can have classes of tools turned off (`tools_off`): `files` (the local file tools and skills), `shell` (commands and code), `computer` (desktop control), `browser` (the built-in Browser), `mcp` (every other connected MCP server), `schedules` (creating and managing plans), `subagents` (child agents and `bot_task` dispatch), and individual non-browser MCP servers as `mcp:<server_id>` (where `<server_id>` is a valid MCP server id, including plugin-declared MCP servers). Turning `files` off turns `shell` off too (and setting `dir_policy.mode` to `"none"` turns both `files` and `shell` off). Every conversation that runs as the Bot (its main, side, channel and earlier chats, its greeting, its plan runs, tasks handed to it and their child agents) goes without those tools from its next turn on; a running turn keeps the tools it started with. With `files` off a message carrying a file, folder, host path or skill reference is refused (`400` on the turn; a channel message with a file gets the refusal back), images still go, the conversation has no skill catalogue, and a large tool output keeps only its preview. With `shell` off a wake's command pre-check is refused; a URL pre-check stays. While a Bot has any class or `mcp:<server_id>` off, its plans are its own: a standalone plan of that Bot or a follow-up in one of its chats, never another Bot's or the primary's, a Task's or an external agent's, and it manages only its own plans (listing shows all). A plan's run keeps reporting its outcome even with `schedules` off. The primary cannot be restricted. The primary Bot can change the coarse classes from the conversation as well (preserving any `mcp:<server_id>` entries). While `shell` is on, the other switches limit the Bot's tools, not what a command can reach.

**Legacy Coordinator migration.** On startup, any legacy Project Coordinator chat is smoothly downgraded into an ordinary Project conversation (history preserved, listed under its Project in `GET /v1/sessions`), empty auto-adopted Lead Bot shells with no channels, schedules, or independent chats are removed, and any specialist that carries channels, schedules, or independent chats is detached as a standalone Bot.

Each Bot in the list:

- `id` (string): `bot-` and 16 lowercase hex characters. The primary has one too; it never changes.
- `primary` (bool): true for the first Bot only.
- `created` (string, UTC RFC3339): when the Bot entered the list. For the primary of a Core that had a Bot before the list existed, the time the list was made.
- `configured`, `name`, `description`, `main_session_id`, `bot_provider_id`, `bot_model`, `bot_reasoning_effort`, `task_provider_id`, `task_model`, `task_reasoning_effort`, `chats`: as in Profile. A specialist is always `configured` and always has a main chat, created with it. A Bot whose `bot_provider_id` and `bot_model` are `""` follows the Settings default, the primary and specialists alike; `PUT /v1/bots/{id}` with both `""` clears a Bot's model, and omitting them keeps it.
- `project_id` (string): the project a specialist is bound to; `""` for none and always for the primary.
- `lead_of` (string): present when the Bot is that project's lead.
- `last_message` (string) and `last_message_at` (string, UTC RFC3339): the newest visible user or assistant text of the Bot's main chat (`main_session_id`, never mixing in `channel_chats`), on one line (white space collapsed) and cut at 160 characters with `…`, and when it was written. Tool calls, tool results, non-answer assistant rows (`malformed_tool_call`, `degenerate`, `failed_attempt`, `compaction_summary`, `scratchpad_collapse`), and Core's own notices are skipped. Both are absent while the main chat has no such message. Use them for a list preview; the transcript is the source of truth.
- `unseen` (string, always present): `""`, `result` or `failed`: the Bot's main chat's `unseen`, exactly as that conversation's row on the conversation list would show it (see the sessions reference). A lead's main chat is its project's Coordinator chat. Only the main chat counts: replies in its channel chats (read in the channel app), side chats and earlier chats do not, so opening the main chat and marking it seen (`POST /v1/sessions/{id}/seen`) always clears it. A new Bot's greeting is a reply like any other and shows as `result` until its main chat is marked seen. A scheduled result delivered into the main chat without a turn leaves no mark; the plan's own conversation carries it. `""` for a Bot without a main chat. Core sends `bot.changed` when it changes: a run of the main chat ends, or the chat is marked seen. Older Cores omit it.
- `error` (string): present only when this Bot's stored state could not be read at start; its changes are refused until the file is repaired and Core restarts.
- `system_prompt` (string): on `GET`, `PUT` and `POST` of one Bot only, not in the list.
- `tools_off` (array of strings, always present): the tool classes turned off for this Bot, in the order `files`, `shell`, `computer`, `browser`, `mcp`, `schedules`, `subagents`, followed by any `mcp:<server_id>` entries sorted lexicographically (see Tool permissions). `[]` when none is.
- `avatar` (object, always present): the Bot's picture, `{"set": "planets", "id": "saturn"}`. `set` is the avatar set (only `planets` exists) and `id` one of its planets: `sun`, `mercury`, `venus`, `earth`, `mars`, `jupiter`, `saturn`, `uranus`, `neptune`, `pluto`, `moon`, `comet`. Core sends only the choice: the Gyres apps draw the planet from their own built-in avatar spec, and a client without it can show the name or its own picture. A Bot that chose none gets one derived from its `id`, the same on every start, with `"default": true`; `default` is absent on a chosen avatar. Clients never compute the default themselves.

## Chats

Each chat:

- `session_id` (string). For a branched side chat this is `<main session id>~sc_<12 lowercase hex>`, a lane of that main chat. It shares the main chat's history through `from_entry` and then continues alone.
- `title` (string). The main chat's stored title is `Main chat`. A channel chat's title is `Feishu` or `Discord`.
- `created` (string, UTC `YYYY-MM-DDTHH:MM:SSZ`).
- `lane` (bool) is present only when true (a branched side chat).
- `from_entry` (string) is present for a branched side chat: the main-chat message id it branched after.
- `ready` (bool) is present only when true. A branched chat is ready once its model snapshot has been copied. A successful branch returns it true.
- `channel` (string) is present for a chat created for a kind (`feishu` or `discord`). It stays after `/new` points the kind at a newer chat.
- `ended` (string, UTC `YYYY-MM-DDTHH:MM:SSZ`) is present after `/new` moved the main-chat pointer, the kind's binding or the project's Coordinator pointer off this chat, or after `PATCH /v1/bot/chats/{id}` closed a project's chat. The chat stays listed and usable; closing it with `closed: false` clears `ended`.
- `project_id` (string) is present on a project's Coordinator chat, on one `/new` set aside, on a project's parallel chat, and on a side chat branched from any of them. The project's current Coordinator chat is the `coordinator_session_id` in `projects`, not the absence of `ended`. A Coordinator chat's `title` is the project's name.
- `parallel` (bool) is present only when true: a project's chat opened next to its Coordinator chat (`POST /v1/bot/chats` with `project_id`). It is never a Coordinator chat and keeps its own `title`. A client shows a project's open chats (no `ended`) as tabs next to its Coordinator chat and the others as its closed chats.
- `thread` (bool) is present only when true: an active parallel conversation owned by this Bot (`POST /v1/bots/{id}/chats`), running with the Bot's full identity, memory, model, directory policy, and tool permissions alongside its `main_session_id`.
- `untitled` (bool) is present only when true: the chat was opened without a title and `title` is the placeholder `New chat`. The owner's first message in the chat (`POST /v1/sessions/{id}/turns`) replaces it with that message's first line, shortened, and clears `untitled`; so does a rename.
- `running` (bool) is true while a live turn holds the chat, including while that turn is `paused` or `pausing`.
- `run_state` (string) while a live turn holds the chat is `running`, `pausing`, `paused`, or `waiting_children` (`running` that is waiting on child runs). When nothing is live but a task is still pending, it is the pending task's state as [`GET /v1/sessions/{id}/run-state`](runs.md#get-v1sessionsidrun-state) derives it: `paused`, `interrupted`, or `blocked`. Otherwise `idle`.

`settings` is never included. The profile's `chats` always include `running` and `run_state`. `POST /v1/bot/chats` without `from` and `project_id` returns the chat without those two fields.

## Tasks

`POST /v1/bot/tasks` returns a task as stored at creation. `GET /v1/bot` returns the same shape later, with status and result fields filled in.

- `id` (string) is `bot_` plus 32 lowercase hex characters.
- `session_id` (string) is the task's own conversation. A hidden task's conversation is a Bot chat and is omitted from the ordinary conversation list.
- `title` (string). An empty title is stored as `Background task`.
- `prompt` (string).
- `source_session_id` (string) is present when the request named one.
- `provider_id` and `model` (strings) are present when a model was pinned for this task.
- `model_pinned` (bool) is present and true when this task must not use the fallback chain.
- `status` (string) is `queued` in the create response, then `running`. Pause sets `paused`, resume sets `running`, stop sets `cancelled`. A finished run sets `completed` or `failed`.
- `result` (string) is present when `completed`: the last assistant text, or `Task completed. Open the task session for the full transcript.` when that text is empty.
- `error` (string) is present when `failed`. It is the run's error, or `task stopped` when the run was aborted and reported no error. A task already set to `cancelled` is left as `cancelled`.
- `created` and `updated` (strings, UTC `YYYY-MM-DDTHH:MM:SSZ`).
- `visible` (bool) is present and true when the task runs in a visible conversation (a `thread: true` parallel thread under its owning Bot for pure native / cross-Bot visible tasks, or an ordinary conversation when targeting a project, directory, worktree, external agent or custom model) or an unlisted worker (`unlisted: true`).
- `unlisted` (bool) is present and true on a hidden worker: a task the Bot started hidden but in a project or directory, on an external agent or on a named model (in a project's Coordinator chat, every hidden task, in that project). Its conversation is an ordinary one (no Bot prompt or tools; the Bot can send it more messages), yet it is omitted from `GET /v1/sessions`, archived included. List a project's workers with `GET /v1/projects/{project}/activity`; open one by its `session_id` as an ordinary conversation.
- `project_id` and `cwd` (strings) are present when the task's conversation works in a project or a directory.
- `adopted` (bool) is present and true when the Bot sent into an existing conversation it did not open. `prompt` is then `""`.
- `executor` (string) is present when a visible task or a hidden worker runs on an external agent: `codex`, `grok`, `pi`, `claude`, or `cursor`.
- `run_id` (string) is present once the run whose outcome is reported back exists.
- `delivered` (bool) is present and true once that outcome was handed to the requesting chat.
- `report` (bool) is present and true on a hidden task whose outcome is reported back to the requesting chat (every hidden task created since #1507).
- `reply` (object) is present when the request arrived from a channel: `channel` (kind), `chat_id`, and `message_id`. Absent means the request came from the app.
- `dispatcher_bot_id` (string) is present on tasks a Bot started since Bot-to-Bot dispatch: the id (`GET /v1/bots`) of the Bot whose conversation started it.
- `target_bot_id` (string) is present on a task handed to another Bot: that Bot's id. Its conversation is a hidden Bot session by default, or an active `thread: true` parallel conversation owned by that Bot when `visible` is true.
- `dispatch_chain` (array of strings) is present on a task handed to another Bot, and on a task started while handling one: the Bot ids the work passed through since the owner's message, in order, the target last.

## Agenda

The agenda is work the Bot supervises: what the owner delegated to it or asked it to watch. Only the Bot changes it, through its own tools in Bot chats; no route writes it. Each item stores the owner's intent and pointers to the conversations and Tasks doing the work, never copied transcripts.

- `id` (string) is `ag_` plus 16 lowercase hex characters.
- `title` (string), at most 200 characters.
- `intent` (string) is the owner's acceptance criteria and constraints, at most 4,000 characters.
- `targets` (array) of objects with `session_id` (an ordinary conversation, never a Bot chat) and/or `task_id` (a Task, a Bot task among them). A hidden Bot task is always a `task_id` target: given its conversation's `session_id`, Core stores its `task_id`. `[]` when none.
- `origin_session_id` (string) is the Bot chat the item was created from. Omitted when empty.
- `reply` (object) is present when the item was created from a channel message: `channel` (kind), `chat_id`, and `message_id`.
- `project_id` (string) is present when the item was created from a project's Coordinator chat (or a side chat branched from one). Its messages go to that project's current Coordinator chat, and a channel post about it starts with the project's name in brackets.
- `status` (string) is `active`, `waiting_owner` (parked until the owner answers), `completed`, or `cancelled`. The first two are open.
- `stage` (string) is where the work stands and the next planned step, at most 1,000 characters. Omitted when empty.
- `last_reported` (string) is what the owner was last told, at most 1,000 characters. Omitted when empty.
- `next_check_at` (string, UTC `YYYY-MM-DDTHH:MM:SSZ`) is the item's next follow-up. Omitted when unset.
- `precheck` (object) is present when set: `project_id` (a registered Project), and exactly one of `command` or `url` (`http` or `https`), each at most 2,000 bytes. A `command` runs in `project_id`'s folder, else in the working directory of the item's first target that has one (or the item's project folder); an item whose command has none is refused. Optional fields: `max_every_seconds` (bounded exponential backoff cap in seconds; consecutive unchanged checks double the wait up to this cap and reset on change), `max_skips` (staleness ceiling by consecutive unchanged check count), `max_silent_seconds` (staleness ceiling by unchanged duration in seconds), `non_empty` (boolean; rejects empty, whitespace-only, `{}` or `[]` outputs), `expect` (required substring, up to 500 bytes), and `reject` (disallowed degraded/error substring, up to 500 bytes). Core adds `every_seconds` (how far a check that found nothing new moves `next_check_at`; omitted for the default of 15 minutes), `last_hash` (the output's SHA-256 when the supervisor last looked), `skips` (checks since then that found nothing new), `unchanged_since` and `checked_at`, each omitted until set.
- `verify` (object) is present when set: optional completion gate `{project_id?, command?, require_targets_settled?}` requiring at least `command` or `require_targets_settled: true`. Owner turns may freely set, update or remove `verify`; non-owner turns may add or tighten it when absent, never remove it, relax `require_targets_settled`, or change an existing `command` or `project_id`. Before non-owner completion can mark the item `completed`, Core verifies that all targets are settled without active runs, pending approvals or unresolved error/blocked states (when `require_targets_settled` is true) and runs `command` under the controlled project/target scope and unattended approvals requiring exit code 0; a failure refuses completion and returns the failure reason.
- `auto_steps` (int) counts the advances made without the owner since the owner last resumed the item. `max_auto_steps` (int, 1 through 50) is its limit; a new item gets the default.
- `daily_tokens` (int) is a daily token limit: the tokens the item's target conversations and Tasks used since local midnight, plus the supervisor's own (its current and kept sessions). Omitted when unset.
- `idle_wakes` (int) counts the follow-ups (`next_check_at` falling due) that woke the supervisor since it last advanced the item or the owner resumed it. Omitted when 0.
- `waiting_since` (string, UTC RFC3339 with fractional seconds) is when the item last became `waiting_owner`. Omitted until then.
- `created_at` and `updated_at` (strings, UTC `YYYY-MM-DDTHH:MM:SSZ`).

At most 20 items are open at once. Settled items beyond the 50 most recently settled are dropped, earliest settled first. A Bot turn the owner did not start (a background, scheduled, woken, or task-result turn) cannot raise `max_auto_steps`, raise or remove `daily_tokens`, change an item's `title` or `intent`, move a `waiting_owner` item out of waiting (resume, complete or cancel it), or reopen a settled one. When the owner resumes an item, `auto_steps` and `idle_wakes` return to 0. One exception lets such a turn resume, complete or cancel a `waiting_owner` item: Core sees the owner already dealt with it at a target after `waiting_since` — an owner message (not one the Bot sent, not a scheduled run's prompt, not a wake or goal continuation) or an approval the owner gave in a target conversation, a target conversation archived, or a target Task `complete`, `completed` or `cancelled`. It does not reset `auto_steps`.

### Supervisor

Core runs the agenda in the background in one hidden Bot session, the supervisor. It is not in `chats`, the conversation list, the archived list or search (neither the app's nor a model's `session_search`), and neither are the sessions it rotated out of (up to 5 are kept; older ones are deleted, their usage records kept). `DELETE /v1/sessions/{id}` refuses them. The supervisor only coordinates: its turns have the Bot's radar, agenda, task (list, create, send), outbox and wait tools and `session_search`, and no tool that writes files, runs commands, controls the desktop, asks the owner a question, sets goals or schedules, manages skills, starts subagents or shows anything. The supervisor runs one unattended turn at a time on a batch of events: a Bot task or a run in a target conversation settled, a target Task needs attention (blocked, capped, usage or budget limited, or an approval waits; such a Task gets no static notice in the main chat), an item's `next_check_at` fell due, or the owner resumed an item. An outcome or Task notice that no active item watches goes to the chats as before. Events and batches are kept in the claim log, so a restart neither loses nor repeats one.

Each `bot_task` create or send of the supervisor names the item it advances and counts one `auto_steps`; a send reaches only the item's targets and is refused while the owner is active in that conversation (a live run the owner started, or an owner message in the last 3 minutes). At `max_auto_steps`, or when `daily_tokens` is used up, Core refuses, sets `waiting_owner` and tells the owner itself. A follow-up that would wake the supervisor counts too: once `idle_wakes` reaches `max_auto_steps` (follow-ups without an advance), or `daily_tokens` is used up, Core sets `waiting_owner` and tells the owner instead of waking it.

The supervisor's single wake (source `bot_supervisor`, see the runs reference) follows the earliest `next_check_at` of the active items. When it fires, each due item's pre-check runs first: an unchanged valid output moves the item on by `every_seconds` (doubling up to `max_every_seconds` when configured) without a model request, unless `max_skips` or `max_silent_seconds` is reached, in which case Core wakes the supervisor with a `check_due` event marked `stale: true`. A command pre-check runs unattended: a command that only reads files (one of `cat`, `head`, `tail`, `ls`, `wc`, `stat`, `pwd`, written as plain words without shell syntax) runs without approval; `git` is not among them, since a repository can configure programs that even its reading commands run; any other needs a grant or the unattended `allow` policy. A pre-check that fails — including a 2xx response or zero-exit command that violates `non_empty`, `expect`, or `reject` — wakes the supervisor with the failure in the event's `error` without replacing `last_hash`.

The supervisor reaches the owner only through its outbox: the message is recorded in the item's Bot chat (the main chat when that chat is gone), as a delivered record like a scheduled result, and posted to at most one channel (see Notices): the item's `reply` channel, else the one `notify_target` names. An `escalate` message also sets `waiting_owner`; a `complete` one first enforces any `verify` contract on the item and, on success, completes the item and sets `last_reported` (on failure, completion is refused and nothing is sent). Messages are kept in `<data>/bot/outbox.json` until delivered, so a restart finishes a delivery without recording or posting it twice; a post interrupted mid-send is not retried.

A supervisor run that sends nothing through the outbox leaves one display-only row at the end of the main chat: a user-role record with `metadata.internalMessage` `supervisorNotice` and `metadata.supervision` (`runId`, `supervisorSessionId`, and when known `providerId`, `model`, `agendaIds`, `targetSessionIds`, `triggers`, `tools`, `status`, `inputTokens`, `outputTokens`, `startedAt`, `finishedAt`; `summary` may be empty). The row never reaches the model and starts no turn; its text is only for a client that does not know it. Clients show consecutive rows as one line and open the runs through `GET /v1/bot/supervisor/runs`.

In a Bot chat turn the owner started, a `bot_task` `send` that succeeds into a target of a `waiting_owner` item also resumes that item (`active`, `auto_steps` 0) and wakes the supervisor, as resuming it does. A turn the owner did not start, and the supervisor, never resume an item this way.

A Bot chat's `bot_task` `create` may name an open item (`agenda_id`): the new task joins the item's targets before its run starts (a visible task's conversation, a hidden task's id), so its outcome goes to the supervisor however fast it settles; without one, its outcome comes back to the chat as before. A `waiting_owner` item takes such work only in a turn the owner started, which resumes it (`active`, `auto_steps` 0).

A `bot_task` `send` into a conversation whose run waits on an approval queues the message and also answers `blocked_on_approval: true`, `pending_approvals` (the waiting tools' labels) and `warning`: the run reads the message only after a person decides the approval. The Bot cannot decide approvals.

After `/new`, a report for a chat it set aside (a task outcome, a supervisor message) goes to the slot's current chat: the main chat's, or that channel kind's current chat, which still answers the channel message.

### Notices

Core's own notices to the owner are never broadcast. Each is recorded in a Bot chat and posted to at most one channel: supervisor messages, needs-attention notices of Tasks, and idle reminders. Channels here are channel apps (instances, see Channel instances), never just a kind. Work that came from a channel app goes back to that app: a Task's notice goes to the app the task was asked from (a Bot task's reply, or the channel chat it was started from or runs in), also when that app talks to a specialist. Everything else follows `notify_target`: `last_active` (the default) posts to the app bound to the primary that the owner last wrote from, a channel kind (`feishu`, `discord`) pins the primary's app of that kind, and `app_only` posts nowhere. A target that is switched off, removed, bound to another Bot since, not configured or has no owner yet keeps the notice in the app (the main chat) only; no other app of the kind stands in. A post is also recorded, once, in that app's current Bot chat, so a reply there has it in context.

A post about work that waits on a person's approval (an idle reminder for an approval, a supervisor `escalate` about an item whose target conversations or Tasks wait on one, a Task's approval notice) is followed by each waiting approval's own card in the owner's direct chat of that kind, the same card a channel turn shows: at most one card per approval and kind. Deciding the approval on any card or in the app updates every card of it; a card for an approval already decided or gone shows as expired when pressed.

Idle reminder: when one of the owner's ordinary conversations (not a Bot chat, a subagent, an archived conversation, a target of an open agenda item, or the open attempt of an unsettled Task, which get Task notices) waits on a tool approval, stopped `interrupted` or `blocked`, or ended `failed` (its `unseen` is `failed`, from a run the owner or an external agent started), and nobody has looked at it for `idle_nudge_minutes`, Core sends one reminder: a record in the main chat and one post as above. Looking is an owner message there or `POST /v1/sessions/{id}/seen` within the last 2 minutes; the wait counts from the later of the condition starting and the last look. A condition older than 24 hours is not reminded. Each condition of a run is reminded once, also across restarts. The records name the conversation (`[Session ID: <id>, Title: <title>]`) and carry `metadata.targetSessionId`. Core never approves, sends or changes anything in that conversation.

## Memory

`content` is the whole memory file, raw. A missing file is `""`.

A line `<!-- gyres:bot-rules -->` that starts the text or follows a newline, and ends the text or is followed by a newline, splits the file. Text before it, trailing whitespace removed, is the owner's notes. Text after it, trimmed, is the Bot-written rules. With no such line, the whole file is the owner's notes.

Rules are entries joined by a blank line, `---`, and a blank line. An entry the Bot writes is the rule, then a newline, then `— `, then the Core host's local date `YYYY-MM-DD`, then ` · `, then `Web`, `Feishu`, or `Discord`.

`version` is the SHA-256 of the raw file bytes as 64 lowercase hex characters, or `""` when `content` is empty. Send it back on `PUT` or `rollback` to avoid overwriting a newer file.

The Bot-written rules section holds at most 8,000 Unicode characters when written by the Bot. Every content-changing write (owner `PUT`, Bot rule update, or rollback) appends a full-file snapshot to the Bot's rolling 10-version history (`GET /v1/bot/memory/history`, `POST /v1/bot/memory/rollback`, and the per-Bot `/v1/bots/{id}/memory/{history,rollback}` routes).

## Channels

Channel routes are administrator only. Kinds, in list order, are `feishu` and `discord`. Credentials are never returned: no Feishu app secret and no Discord token.

**Channel instances.** Each connected app (a Feishu or Lark app, a Discord bot) is a channel instance with an `id`, a `kind` and the Bot it talks to (`bot_id`, an id from `GET /v1/bots`). A Core may have several instances of one kind, but each Bot has at most one instance of each kind, and one app (Feishu `app_id`, Discord application) is connected on one instance only. An instance created without a Bot talks to the primary. A message on an instance becomes a user message in that Bot's channel chat of the instance's kind: one persistent chat per instance, separate from the Bot's main chat, with the Bot's identity, memory, skills and approval rules. Its reply, progress, approval cards and files go back only to the instance the message came from, and only that instance's owner is answered. `/new` in the app, or `POST /v1/bot/chats/{id}/new` on that chat, starts a fresh channel chat for that instance only; the one set aside stays the Bot's chat (listed in its `chats`, `ended` set). Moving an instance to another Bot stops its running turn, drops the messages waiting behind it and sets the old Bot's channel chat aside; the new Bot's chat starts with the next message. A report to the old Bot's chat no longer posts on the moved app. Removing an instance deletes its credentials; its Bot keeps the channel chat for a later app of the kind. A new instance of a kind for the primary takes the kind as its id while no instance has it and that id was not removed while it talked to a specialist; any other new instance gets `<kind>-<8 hex>`, so results and notices meant for a removed app never reach another Bot's app. A scheduled plan names the instance it delivers to (see the schedules routes) and follows it to another Bot; notices go to the instance their work came from, else as `notify_target` says (see Notices).

The first instance of a kind has the kind as its `id` (`feishu`, `discord`); later ones have the kind followed by `-` and 8 hexadecimal characters. A Core from before instances turns its Feishu app and its Discord bot into one instance each, bound to the primary, keeping their chats.

`/v1/bot/channels/{kind}` addresses the primary's instance of that kind, as before instances; `/v1/bot/channel-instances/{id}` addresses any instance. Both take the same bodies and return the same objects.

`GET /v1/bot/channels` and `PUT /v1/bot/channels` return:

- `display.settings`, the stored global display object. Unset fields are omitted, so `{}` means nothing is stored. A field that is present is set, including `false` and `0`.
- `display.builtin`, what an unset field resolves to when the kind has no built-in of its own. See the values below.
- `channels`, one object per kind: the primary's instance of that kind, or the kind not set up.
- `feishu`, the same object as the `feishu` element of `channels`.
- `instances`, one object per channel instance, in the order they were created.

Each channel object:

- `id`, the instance. Omitted while the kind has no instance for the primary.
- `kind` (`feishu` or `discord`).
- `bot_id`, the Bot the instance talks to. Omitted with `id`.
- `chat_session_id`, the instance's current channel chat on that Bot. Omitted before its first message.
- `configured` (bool). False deletes nothing about display: a display override outlives the credentials.
- `enabled` (bool). False when not configured. When configured, false means the credentials are kept and the connection is down.
- `owner_bound` (bool). True after an owner is bound.
- `claim_code` (string, 6 digits, leading zeros kept) is present after a manual setup until the owner claims it. The owner sends a direct message whose text, with surrounding whitespace removed, is exactly this code. The first such sender is the owner. Other messages before that are ignored. After a claim, `owner_bound` is true and `claim_code` is omitted. Scan-to-create binds the scanning user and has no claim code.
- `state` (string) is present while a connection is up: `connecting`, `connected`, `reconnecting`, or `error`. Omitted when the kind is not configured or is switched off. A new connection starts at `connecting`.
- `error` (string) is present when the connection reports one.
- `display` is that instance's display view (the kind's when it has no instance): `override` (stored instance override, `{}` when none), `inherited` (resolved with no override), and `effective` (resolved with the override). `inherited` and `effective` always include every display field.
- Feishu, once configured: `brand` (`feishu` or `lark`), `app_id`, `bot_name`.
- Feishu, while a scan is in progress or has failed and not been cleared: `registration`. `state` is `waiting` or `failed`. While waiting, `url` is the link to show as a QR code and `expires_at` is when it expires (RFC3339, Core host offset), both omitted until the link is known. On failure, `error` is set and `url` is omitted.
- Discord, once configured: `bot_name`, `application_id`, and `invite_url`. `invite_url` is the link that adds the bot to a server the owner is in, which is what lets them open a direct message. Its query has `client_id` set to the application id, `scope` `bot`, `permissions` `67584`, and `integration_type` `0`. Omitted when there is no application id.

Display fields. A value resolves, first one set wins, from the kind override, the global setting, the kind's built-in, then the global built-in. `tool_progress_command` and `followup_grace_seconds` skip the kind override and the kind built-in.

| Field | JSON type | Allowed | Global built-in | Kind built-in |
| --- | --- | --- | --- | --- |
| `tool_progress` | string | `off`, `new`, `all`, `verbose`, `log` | `all` | Feishu `new`, Discord `all` |
| `tool_progress_grouping` | string | `accumulate`, `separate` | `accumulate` | none |
| `show_reasoning` | bool | | false | false |
| `reasoning_style` | string | `code`, `blockquote`, `subtext` | `code` | Discord `subtext` |
| `interim_assistant_messages` | bool | | true | true |
| `long_running_notifications` | bool | | true | true |
| `cleanup_progress` | bool | | true | none |
| `tool_preview_length` | int | 0 through 100000 | 0 | Feishu and Discord 40 |
| `tool_progress_command` | bool | global only | false | none |
| `busy_input_mode` | string | `steer`, `queue`, `interrupt` | `steer` | none |
| `followup_grace_seconds` | number | 0 through 60 | 3 | none |

`tool_progress` is how much tool activity a channel shows: `off` none, `new` when the tool changes, `all` every call, `verbose` every call with its arguments, `log` nothing in the chat. `accumulate` edits one bounded progress draft in place (folding in interim narration when `interim_assistant_messages` is true); `separate` sends one message per item. When `cleanup_progress` is true, progress messages are deleted once the final reply lands (kept on failure or cancellation); the persisted session transcript is never modified. `tool_progress_command` lets the owner send `/verbose` in the channel, which moves that kind's `tool_progress` one step along `off`, `new`, `all`, `verbose`, `log`, then back to `off`, and saves the step as the kind's override. `busy_input_mode` is what a direct message does while that kind's chat is busy: `steer` adds the message to the running turn or waits if that is refused, `queue` waits, `interrupt` stops the running turn (it waits instead when that chat has subagents or is compacting). `followup_grace_seconds` is how long after a turn starts a new message waits instead of interrupting; `0` turns that off.

`display.builtin` is the global built-in column: `tool_progress` `all`, `tool_progress_grouping` `accumulate`, `show_reasoning` false, `reasoning_style` `code`, `interim_assistant_messages` true, `long_running_notifications` true, `cleanup_progress` true, `tool_preview_length` 0, `tool_progress_command` false, `busy_input_mode` `steer`, `followup_grace_seconds` 3.

A `PUT` of `display` replaces the whole stored object. A field left out is cleared, not kept. `{"display":{}}` clears it. Unknown fields are rejected.

### GET /v1/bot

Auth: any key
Effect: Returns the Bot profile. It creates nothing: before the Bot is saved, `main_session_id` may be `""` and `chats` empty. When a main chat exists, the first read in this process also finishes or drops side chats left half-created or half-deleted.

Request: no body.

Response: `200`

```json
{
  "configured": true,
  "name": "Research Bot",
  "description": "Keeps long-running work moving.",
  "main_session_id": "2026-10-14T12-02-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b",
  "task_provider_id": "",
  "task_model": "",
  "bot_provider_id": "",
  "bot_model": "",
  "bot_reasoning_effort": "",
  "task_reasoning_effort": "",
  "chats": [
    {
      "session_id": "2026-10-14T12-02-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b",
      "title": "Main chat",
      "created": "2026-10-14T12:02:00Z",
      "running": false,
      "run_state": "idle"
    }
  ],
  "channel_chats": {},
  "chat_rotation": true,
  "unified_chats": true,
  "side_chat_branches": true,
  "tasks": [],
  "system_prompt": "You are the user's persistent local Gyres Bot.",
  "agenda": [],
  "notify_target": "last_active",
  "notify_channel": "feishu",
  "idle_nudge_minutes": 10,
  "avatar": {"set": "planets", "id": "saturn"}
}
```

`notify_target` is where notices without a channel of their own go (see Notices): `last_active`, `app_only` or a channel kind. `notify_channel` is the channel app id it resolves to now (an app id such as `feishu-1a2b3c4d`, not only a kind), `""` when notices stay in the app. `idle_nudge_minutes` is the idle reminder's wait, `0` when reminders are off; the default is 10.

`system_prompt` above is only the opening sentence. The field is the full assembled prompt: that introduction, then ` Your name is Research Bot.`, a space, the description, then the fixed style section. Before any save, `configured` is false, `name` is `Gyres Bot`, and `description` is the built-in guidance.

Errors:

- `500` the Bot state file is damaged (the message names it), or a half-finished side chat could not be repaired

Events: `bot.changed` when a repair changes the chat list. A read that changes nothing emits nothing.

### PUT /v1/bot

Auth: any key
Effect: Saves the name and description, and optionally the task model or the Bot model. The description sent here is kept as sent, including empty. Also creates the main chat if it does not exist yet, before the profile is saved, so a configured Bot always has one.

Request:

```json
{
  "name": "Research Bot",
  "description": "Keeps long-running work moving.",
  "task_provider_id": "provider-b",
  "task_model": "model-b"
}
```

- `name` (string, required). Trimmed. Empty or whitespace-only is rejected. The body is one JSON object of at most 65536 bytes.
- Bot names are unique: a name another Bot of the list already has is rejected (`409`, code `bot_name_taken`). Names compare after trimming and Unicode case folding, so `Writer`, `writer` and ` WRITER ` are the same name; scripts without case, such as Chinese, compare as written. Every Bot counts, the primary included, under the name `GET /v1/bots` shows (`Gyres Bot` before the primary's first save). Saving a Bot under its own current name, in any case, is accepted, also when Bots shared that name before this rule; such names are not changed by Core.
- `description` (string). Trimmed. Omitted is `""` and clears a description already saved. Send the current description back when a save should keep it.
- `task_provider_id` and `task_model` (strings). Omit both to leave the task model unchanged. Send both as `""` to clear it. Send both non-empty to pin it. Any other combination is rejected, including one empty and one non-empty. The same rule applies to `bot_provider_id` and `bot_model`, and (on the primary Bot) to `supervisor_provider_id` and `supervisor_model`.
- `bot_reasoning_effort`, `task_reasoning_effort`, and `supervisor_reasoning_effort` (strings, optional). Omitted keeps the effort while the model stays the same and clears it when the same body changes that model. `""` is the model's default. A non-empty value must be one of the model's `reasoning_efforts` (`GET /v1/models`) and needs that model set.
- `notify_target` (string, optional): `last_active`, `app_only`, or a channel kind of this Core. Omitted keeps the stored value.
- `idle_nudge_minutes` (int, optional): 0 through 1440; `0` turns idle reminders off. Omitted keeps the stored value.
- `avatar` (object or `null`, optional): `{"set": "planets", "id": <planet>}` chooses the Bot's avatar (see Bot list); `null` returns it to the default. Omitted keeps it. A `default` key in it is ignored: sending a default back stores it as chosen. Any other set, planet or value is rejected and nothing is saved.
- `tools_off` (array of strings or `null`, optional): the whole new list of tool classes and optional `mcp:<server_id>` entries turned off (see Tool permissions); `[]` turns everything on. Omitted or `null` keeps it. An unknown entry is rejected. `files` brings `shell` along. Only `[]` is accepted for the primary. An entry name a newer Core stored and this one does not know is kept and not shown.
- A non-empty provider id of `local-codex`, `local-grok`, `local-pi`, `local-claude`, or `local-cursor` is rejected. Other fields are ignored.

Response: `200` the profile, same shape as `GET /v1/bot`, after the save and after the main chat exists.

Errors:

- `400` bot name is required. Also for a body that is not JSON or is larger than 65536 bytes.
- `400` task_provider_id and task_model must be set together
- `400` bot_provider_id and bot_model must be set together
- `400` supervisor_provider_id and supervisor_model must be set together
- `400` unknown or unavailable model (a Bot or supervisor model that is not available now)
- `400` unsupported reasoning_effort for this model
- `400` reasoning_effort needs a model
- `400` Bot conversations run on a configured provider, not an external agent
- `400` notify_target must be last_active, app_only or a channel kind
- `400` idle_nudge_minutes must be 0 through 1440
- `400` avatar is not `null` or a known set and planet
- `400` an unknown class in `tools_off`, or a non-empty `tools_off` for the primary
- `400` the primary Bot works outside projects (a non-empty `project_id` or any `project_directories`)
- `409` another Bot already has this name. The body adds `"code": "bot_name_taken"`, and the message names that Bot's id. Nothing is saved.
- `500` the profile could not be saved, or the main chat could not be created. A failure while creating the main chat leaves the profile unsaved. Also an `avatar` while the Bot list cannot be used; nothing is saved.

Events: `bot.changed`. Also `sessions.changed` when this call creates the main chat.

### GET /v1/bot/memory

Auth: any key
Effect: Returns the memory file and its version. Changes nothing.

Request: no body.

Response: `200`

```json
{
  "content": "Prefer concise research notes.",
  "version": "ab3dde22904e89dda9261e2d905489478b3d23c55d3bb8612fcd3200fe0cbd1b"
}
```

`version` above is the SHA-256 of that exact `content`. An empty file uses `""`. Optional `consolidation` (`{last_at?, last_attempt?, writes_since, last_error?, last_summary?}`) is included once Bot rules have recorded writes or consolidation runs. See Memory.

Errors: none.

Events: none.

### PUT /v1/bot/memory

Auth: any key
Effect: Replaces the whole memory file with `content` and records a rolling history snapshot when the content changes. Bot conversations pick the new text up on their next turn.

Request:

```json
{
  "content": "Prefer concise research notes.",
  "version": "ab3dde22904e89dda9261e2d905489478b3d23c55d3bb8612fcd3200fe0cbd1b"
}
```

- `content` (string). Stored exactly, including an empty string. The body is one JSON object of at most 262144 bytes. This save is not limited to 8000 characters; that limit applies to the Bot-written section when the Bot writes it.
- `version` (string, optional). When present, it must equal the current version or the save is refused and the file is left unchanged. Omit it, or send JSON `null`, to save unconditionally. `""` matches only an empty file.
- A client that edits the owner's notes and wants to keep the Bot-written rules must send the marker line and the rules after it as part of `content`.

Response: `200` the memory view, same shape as `GET /v1/bot/memory`, with the new `version`.

Errors:

- `400` invalid json. Also when the body is larger than 262144 bytes.
- `409` Bot memory changed; reload before saving
- `500` the file or history file could not be read or written

Events: `bot.changed` after a successful write.

### GET /v1/bot/memory/history

Auth: any key
Effect: Returns up to 10 rolling full-file snapshots of the primary Bot's memory file, newest first. Changes nothing. The response sends `Cache-Control: no-store`.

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
      "version": "ab3dde22904e89dda9261e2d905489478b3d23c55d3bb8612fcd3200fe0cbd1b",
      "content": "Prefer concise research notes."
    }
  ]
}
```

- `entries` is `[]` when no snapshots exist. Each entry has `id`, `at` (RFC 3339 UTC), `origin` (`initial`, `tool`, `user`, `consolidate`, or `rollback`), `reason`, optional `session_id`, `version` (SHA-256 hex of `content`, or `""` when empty), and `content`.

Errors:

- `500` the history file could not be read or is corrupt

Events: none.

### POST /v1/bot/memory/rollback

Auth: any key
Effect: Restores the primary Bot's whole memory file to a recorded snapshot. When `version` is provided, it must match the current memory version. A content-changing rollback records a new `rollback` snapshot so rollback itself is reversible, and returns the updated memory view. The response sends `Cache-Control: no-store`.

Request:

```json
{
  "id": "a1b2c3d4e5f6789012345678",
  "version": "ab3dde22904e89dda9261e2d905489478b3d23c55d3bb8612fcd3200fe0cbd1b"
}
```

- `id` (string) is required.
- `version` (string, optional). When present, it must equal the current memory version or the rollback is refused with `409`. Omit it, or send JSON `null`, to roll back unconditionally.

Response: `200` the memory view, same shape as `GET /v1/bot/memory`.

Errors:

- `400` id is required, or invalid json
- `404` history snapshot not found
- `409` Bot memory changed; reload before saving
- `500` the memory file or history file could not be read or written

Events: `bot.changed` when the file content changed.

### POST /v1/bot/memory/consolidate

Auth: any key
Effect: Runs slow-path consolidation immediately on the primary Bot's `bot_rules` section below `<!-- gyres:bot-rules -->`, leaving the owner's notes above the marker byte-for-byte untouched. If `bot_rules` is empty, returns a no-op without calling a model. Output is validated against the 8,000-character limit and the AI-write credential guard; when content changes, a `consolidate` history snapshot is recorded. The response sends `Cache-Control: no-store`.

Request: no body.

Response: `200`

```json
{
  "changed": true,
  "summary": "Merged overlapping formatting rules.",
  "content": "Owner notes.\n\n<!-- gyres:bot-rules -->\n\nConcise replies.\n— 2026-10-14 · Web\n",
  "version": "ab3dde22904e89dda9261e2d905489478b3d23c55d3bb8612fcd3200fe0cbd1b",
  "consolidation": {
    "last_at": "2026-10-14T12:05:00Z",
    "last_attempt": "2026-10-14T12:05:00Z",
    "writes_since": 0,
    "last_summary": "Merged overlapping formatting rules."
  }
}
```

Errors:

- `409` Bot memory changed concurrently while consolidating; retry
- `500` the memory or consolidation state file could not be read or written
- `502` consolidation model unavailable, returned invalid output, exceeded 8,000 characters, or failed the credential guard

Events: `bot.changed` when the file content changed.

### GET /v1/bots

Auth: any key
Effect: Returns every Bot, the primary first, then the specialists in the order they were created. Creates nothing.

Request: no body.

Response: `200`

```json
{
  "bots": [
    {
      "id": "bot-4f1c2a907b6e4d11",
      "primary": true,
      "created": "2026-11-25T03:30:33Z",
      "configured": true,
      "name": "Research Bot",
      "description": "Keeps long-running work moving.",
      "main_session_id": "2026-10-14T12-02-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b",
      "bot_provider_id": "",
      "bot_model": "",
      "bot_reasoning_effort": "",
      "task_provider_id": "",
      "task_model": "",
      "task_reasoning_effort": "",
      "chats": [],
      "channel_chats": [
        {"instance_id": "feishu", "kind": "feishu", "session_id": "2026-10-14T12-05-00_9a0b1c2d-3e4f-4a5b-8c6d-7e8f9a0b1c2d"}
      ],
      "avatar": {"set": "planets", "id": "mars", "default": true}
    }
  ]
}
```

`channel_chats` lists the channel apps bound to that Bot (see [Channels](#channels)), each with its current channel chat on the Bot. `session_id` is empty until the app's first message. List these chats under the Bot; a chat that an earlier `/new` or a move set aside is in `chats` with `ended` set.

Errors:

- `500` the stored Bot list cannot be used (damaged, written by a newer Core, or missing while specialists exist). The message names the file. The primary keeps working through `/v1/bot`.

Events: none.

### POST /v1/bots

Auth: any key
Effect: Creates a specialist Bot with its main chat.

Request: the body of `PUT /v1/bot`, with the same rules for `name`, `description`, the model fields, `avatar` and `tools_off`, and optionally `project_id` (string, a registered project's id; see Project binding) or `project_directories` (object, see Directories instead of a project; never both). `notify_target` and `idle_nudge_minutes` are the primary's and are ignored here.

```json
{
  "name": "Release Writer",
  "description": "Drafts release notes from merged pull requests.",
  "bot_provider_id": "provider-a",
  "bot_model": "model-a",
  "project_directories": {"primary": "/Users/me/src/app", "roots": ["/Users/me/src/docs"]}
}
```

Response: `201` the new Bot, with `system_prompt`; with `project_directories`, its `project_id` is the project reused or created for them.

Errors:

- `400` the same errors as `PUT /v1/bot` for the fields above
- `409` another Bot already has this name (`code` `bot_name_taken`, as for `PUT /v1/bot`). Nothing is created.
- `400`, `409` the project in `project_id` is not registered, or its primary directory cannot be used; the Bot is created, unbound, and the message names it
- `400` both `project_id` and `project_directories`; no primary directory; a directory that is not an absolute path or cannot be used, or more than 32 (the message of `POST /v1/projects`). Nothing is created.
- `500` the Bot list cannot be used, or the Bot or its main chat could not be saved. Nothing is left behind, a project created for `project_directories` included.

Events: `bot.changed`, `sessions.changed`.

### GET /v1/bots/{id}

Auth: any key
Effect: Returns one Bot, with `system_prompt`. Creates nothing.

Path: `id` a Bot id from `GET /v1/bots`.

Response: `200` the Bot.

Errors:

- `404` bot not found
- `500` the Bot list cannot be used, or this Bot's state file is damaged

Events: none.

### PUT /v1/bots/{id}

Auth: any key
Effect: Saves a Bot's profile. For the primary this is `PUT /v1/bot`, with the same body and effects. For a specialist it saves the name, description, models, `tools_off`, and `dir_policy`, and first gives it a fresh main chat when its main chat was deleted or archived.

Request: the body of `PUT /v1/bot`. A specialist ignores `notify_target` and `idle_nudge_minutes`. `dir_policy` (object, optional) sets directory access control: `{ "mode": "unrestricted" | "allowlist" | "none", "allow_paths": [...], "deny_paths": [...] }` (entries may be `project:<id>`, absolute or `~/` paths, or globs; `deny_paths` always takes precedence over `allow_paths`). Setting `dir_policy.mode` to `"none"` on a specialist synchronizes `tools_off` to disable `files` and `shell`. Bots are independent of projects; passing a non-empty `project_id` or `project_directories` returns `400`.

Response: `200` the Bot, with `system_prompt` and `dir_policy`.

Errors:

- `400` the same errors as `PUT /v1/bot`
- `400` non-empty `project_id` or `project_directories` (Bots no longer bind to a single project; use `dir_policy` instead)
- `400` invalid `dir_policy.mode`, more than 128 rules in `allow_paths` or `deny_paths`, or `dir_policy.mode = "none"` for the primary Bot
- `400` a non-empty `tools_off` for the primary Bot; nothing is saved
- `404` bot not found
- `409` another Bot already has this name (`code` `bot_name_taken`, as for `PUT /v1/bot`). Nothing is saved.
- `500` the Bot could not be saved

Events: `bot.changed`; `sessions.changed` when a main chat is created.

### POST /v1/bots/{id}/dir-policy/check

Auth: admin (first user)
Effect: Evaluates whether a path is allowed under the Bot's saved `dir_policy` (or an optional unsaved draft `dir_policy` supplied in the request body), using Core's exact canonical path, project expansion, and glob rules.

Path: `id` a Bot id from `GET /v1/bots`.

Request:

```json
{
  "path": "~/workspace/gyres/README.md",
  "dir_policy": {
    "mode": "allowlist",
    "allow_paths": ["project:proj-id"],
    "deny_paths": ["~/.ssh", "**/.env*"]
  }
}
```

`dir_policy` is optional; when omitted, the Bot's currently saved `dir_policy` is evaluated.

Response: `200`

```json
{
  "allowed": true,
  "reason": "allowed by directory allowlist rule \"project:proj-id\"",
  "matched_rule": "project:proj-id"
}
```

Errors:

- `400` missing `path` or invalid `dir_policy`
- `404` bot not found
- `500` the Bot list cannot be used

Events: none.

### DELETE /v1/bots/{id}

Auth: any key
Effect: Deletes a specialist: a project's lead stops leading it first (the project has no lead then), then each of its chats is archived, then removes it from the list with its state and memory file. Its archived chats stay in the archive as ordinary conversations; a conversation unarchived from there no longer runs as that Bot.

Path: `id` a specialist's id.

Response: `200`

```json
{ "id": "bot-0a1b2c3d4e5f6071" }
```

Errors:

- `404` bot not found
- `409` the primary Bot cannot be deleted
- `409` a chat of this Bot is running; stop it first
- `500` the list could not be saved

Events: `bot.changed`, `sessions.changed`.

### POST /v1/bots/{id}/chats

Auth: any key (first user)
Effect: Opens a new parallel conversation belonging to Bot `id` (primary or specialist) alongside its `main_session_id`. Ensures the Bot's `main_session_id` exists first. The new conversation runs with the Bot's full identity, memory, model, directory policy, and tool permissions, while `main_session_id` and `channel_chats` remain the pinned slots for incoming channel messages, cross-Bot `bot_send`, and fallback notices.

Path: `id` a Bot id from `GET /v1/bots`.

Request: optional JSON object of at most 4096 bytes (an empty body or `{}` is allowed).

```json
{ "title": "Release checklist" }
```

- `title` (string, optional). Trimmed and whitespace-collapsed, at most 100 characters. When omitted or empty, the chat gets the placeholder title `New chat` with `untitled: true`, and the owner's first message automatically names it.

Response: `201` the new chat object with `thread: true`, `running: false`, and `run_state: "idle"`.

```json
{
  "session_id": "2026-10-14T12-08-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b",
  "title": "Release checklist",
  "created": "2026-10-14T12:08:00Z",
  "thread": true,
  "running": false,
  "run_state": "idle"
}
```

Errors:

- `400` invalid json or title longer than 100 characters
- `404` bot not found
- `500` the Bot list or state file cannot be used, or the chat could not be created

Events: `bot.changed` and `sessions.changed`.

### GET /v1/bots/{id}/memory

Auth: any key
Effect: `GET /v1/bot/memory` for this Bot: its own memory file and version. For the primary it is the same file as `/v1/bot/memory`.

Path: `id` a Bot id.

Response: `200` the memory view (see Memory).

Errors:

- `404` bot not found
- `500` the Bot list cannot be used

Events: none.

### PUT /v1/bots/{id}/memory

Auth: any key
Effect: `PUT /v1/bot/memory` for this Bot. That Bot's chats pick the new text up on their next turn.

Path: `id` a Bot id.

Request: as `PUT /v1/bot/memory`.

Response: `200` the memory view.

Errors:

- `400`, `409`, `500` as `PUT /v1/bot/memory`
- `404` bot not found

Events: `bot.changed`.

### GET /v1/bots/{id}/memory/history

Auth: any key
Effect: `GET /v1/bot/memory/history` for this Bot's memory file. For the primary it reads the same history as `/v1/bot/memory/history`.

Path: `id` a Bot id.

Request: no body.

Response: `200` `{ "entries": [...] }`, same shape as `GET /v1/bot/memory/history`.

Errors:

- `404` bot not found
- `500` as `GET /v1/bot/memory/history`, or the Bot list cannot be used

Events: none.

### POST /v1/bots/{id}/memory/rollback

Auth: any key
Effect: `POST /v1/bot/memory/rollback` for this Bot's memory file.

Path: `id` a Bot id.

Request: as `POST /v1/bot/memory/rollback`.

Response: `200` the memory view, same shape as `GET /v1/bots/{id}/memory`.

Errors:

- `400`, `409`, `500` as `POST /v1/bot/memory/rollback`
- `404` bot not found, or history snapshot not found

Events: `bot.changed` when the file content changed.

### POST /v1/bots/{id}/memory/consolidate

Auth: any key
Effect: `POST /v1/bot/memory/consolidate` for this Bot's `bot_rules` section (preserving owner notes above `<!-- gyres:bot-rules -->` byte-for-byte). For the primary it consolidates the same memory as `/v1/bot/memory/consolidate`.

Path: `id` a Bot id.

Request: no body.

Response: `200` same shape as `POST /v1/bot/memory/consolidate`.

Errors:

- `404` bot not found
- `409`, `500`, `502` as `POST /v1/bot/memory/consolidate`, or the Bot list cannot be used

Events: `bot.changed` when the file content changed.

### POST /v1/bot/chats

Auth: any key
Effect: Opens an independent Bot chat or a project's parallel chat. With `project_id`, the chat is a project's parallel chat: a new empty Bot chat bound to the project like its Coordinator chat (the project's directories, instructions, memory, library and skills, the Bot's prompt and tools, the project's Coordinator model), in its own conversation directory, with `parallel` true. Otherwise the chat is a new empty conversation of its own. Static turn-branching via `from` is retired (`side_chat_branches` is `false`); sending a non-null `from` is refused with `400` (`turn branching has been replaced by companion side chats` — open companion side chats via `POST /v1/sessions` with `observes` instead).

Request:

```json
{ "title": "Research thread" }
```

```json
{ "project_id": "p_3f1c2a90" }
```

- `title` (string, optional). Trimmed. Omitted or empty, the chat gets the placeholder title `New chat` with `untitled` true, and the owner's first message names it. The body is one JSON object of at most 4096 bytes.
- `from` (object, retired). Omit it, or send JSON `null`, for an empty Bot chat or project parallel chat. Any non-null `from` value is rejected with `400`.
- `project_id` (string, optional). A registered project's id; the chat opens as that project's parallel chat. A project without folders gets its library created first.
- Other fields are ignored.

Response: `200`

An empty side chat:

```json
{
  "session_id": "2026-10-14T12-05-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b",
  "title": "Research thread",
  "created": "2026-10-14T12:05:00Z"
}
```

A project's parallel chat opened without a title:

```json
{
  "session_id": "2026-10-14T12-07-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b",
  "title": "New chat",
  "created": "2026-10-14T12:07:00Z",
  "project_id": "p_3f1c2a90",
  "parallel": true,
  "untitled": true,
  "running": false,
  "run_state": "idle"
}
```

Errors:

- `400` invalid json. The body is not JSON or is larger than 4096 bytes.
- `400` `turn branching has been replaced by companion side chats` (when `from` is non-null)
- `404` project not found (`project_id`)
- `409` the project's primary directory is missing or cannot be used (`project_id`); nothing is created
- `503` storage unavailable; reconnect and retry
- `503` Core is moving its data directory; try again when it finishes
- `500` the chat could not be created

Events: an empty Bot chat or a parallel chat emits `sessions.changed` for the new conversation and `bot.changed`. It does not create the main chat.

### POST /v1/bot/chats/{id}/new

Auth: any key
Effect: Sets aside the current main chat, the chat a channel kind is bound to now, or a project's current Coordinator chat, and binds a fresh chat with the same model setting and no history. A fresh Coordinator chat is bound to the same project and becomes its `coordinator_session_id`; the memory review of the old one writes that project's memory, and task reports and supervisor messages meant for the old one go to the new one. The old chat stays listed, with `ended` set, and remains usable. Its memory review is queued, immediately if it is idle, otherwise once its current turn finishes. This route does not stop that turn and does not drop messages waiting on a channel.

Path: `id` session id of the current main chat, of the chat a kind is bound to now (`channel_chats`), or of a project's current Coordinator chat.

Request: no body.

Response: `200` the new chat, with `running` false and `run_state` `idle`.

```json
{
  "session_id": "2026-10-14T12-06-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b",
  "title": "Main chat",
  "created": "2026-10-14T12:06:00Z",
  "running": false,
  "run_state": "idle"
}
```

A new main chat has title `Main chat` and `main_session_id` moves to it. A new channel chat has title `Feishu` or `Discord`, `channel` `feishu` or `discord`, and `channel_chats` for that kind moves to it. Refetch `GET /v1/bot` for the updated pointers and the old chat's `ended` time.

Errors:

- `409` only the main chat, a channel's current chat or a Project's Coordinator chat can start a new chat. Also when this chat was already rotated by a concurrent `/new`.
- `409` the project's primary directory is missing or cannot be used, or the project's Coordinator chat changed meanwhile
- `500` the new chat could not be created, including `the chat changed meanwhile; try again` if the binding moved during the write

Events: `sessions.changed` for the new conversation, and `bot.changed`. Also `sessions.changed` for the main chat when this call creates it.

### PATCH /v1/bot/chats/{id}

Auth: any key
Effect: Closes a project's chat, opens it again, or renames a Bot chat. Closing sets `ended` to now: a client lists the chat with the project's closed chats instead of its tabs, task reports for it go to the project's current Coordinator chat, and its memory review is queued (writing the project's memory), immediately if it is idle, otherwise once its current turn finishes. Closing stops nothing and deletes nothing; the chat stays usable. `closed: false` clears `ended`, so the chat is one of the project's open chats again and receives its own reports. A title renames the chat and clears `untitled`.

Path: `id` session id of a chat in `chats`.

Request:

```json
{ "closed": true }
```

```json
{ "title": "Launch email" }
```

- `closed` (boolean, optional). Only a chat with `project_id` can be closed or opened again. Closing a chat that is already closed, or opening one that is open, changes nothing.
- `title` (string, optional). Whitespace is collapsed; 1 to 100 characters. Any Bot chat, including the current main chat and parallel threads, can be renamed.
- At least one of the two is required. The body is one JSON object of at most 4096 bytes.

Response: `200` the chat as `chats` lists it.

```json
{
  "session_id": "2026-10-14T12-07-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b",
  "title": "Launch email",
  "created": "2026-10-14T12:07:00Z",
  "ended": "2026-10-15T09:00:00Z",
  "project_id": "p_3f1c2a90",
  "parallel": true,
  "running": false,
  "run_state": "idle"
}
```

Errors:

- `400` closed or title is required. Also for a body that is not JSON or is larger than 4096 bytes.
- `400` a Bot chat needs a title of at most 100 characters
- `400` only a Project's chats can be closed or opened again
- `404` chat not found. The id is not a Bot chat, or its conversation is gone.
- `409` closing the Bot main chat, a project's current Coordinator chat (`/new` sets that one aside instead), or the chat a channel kind is bound to now
- `500` the chat record could not be saved

Events: `bot.changed` on every change; `sessions.changed` for the chat when its title changes.

### DELETE /v1/bot/chats/{id}

Auth: any key
Effect: Deletes a Bot chat and drops it from the Bot's chat list. A branched side chat closes its lane and leaves the main chat's history in place. Deleting the chat a kind is bound to clears that binding; the kind's next message opens a new chat. Deleting the current main chat of a Bot that has at least one other live, unarchived active parallel thread promotes the first such thread to `main_session_id` before deleting the old chat; deleting a configured Bot's sole active main chat is refused with `409`. Undelivered task reports that were aimed at this chat are aimed at the current main chat instead, with no channel reply.

Path: `id` session id of a Bot chat.

Request: no body.

Response: `200`

```json
{ "session_id": "2026-10-14T12-05-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b" }
```

Errors:

- `404` side chat not found. The id is not a Bot chat, or it is the main chat of an unconfigured primary Bot.
- `404` session not found. The profile still lists the chat but the conversation is already gone. The next `GET /v1/bot` drops that record.
- `409` cannot delete the Bot's only active conversation
- `409` turn already running
- `409` delete the side chats branched from this chat first: `<titles>`. Titles are comma-separated. This applies to a former main chat that still has branched side chats.
- `409` this is the Coordinator chat of the Project `"<name>"`; start a new chat with /new, then delete this one
- `500` the conversation or the chat record could not be removed, including `Cannot remove conversation images` after the conversation itself was removed

Events: `sessions.changed` and `bot.changed` on success.

### POST /v1/bot/tasks

Auth: any key
Effect: Creates a hidden background task, records it, and starts it. The task uses the dispatching Bot's task model when one is pinned, otherwise its Bot model, otherwise Core's default model resolution (a `SourceSessionID` of a project lead's chat dispatches as that lead, with the lead's models only). The response is sent while `status` is still `queued`; the run then moves it to `running`. Creates the main chat first when it does not exist yet. When it settles, its outcome is reported once as a Bot turn in `source_session_id` (or the current main chat when that chat is gone); `report: true` on the task marks this, and `delivered` is set once the report turn is admitted.

Request:

```json
{
  "title": "Quick research",
  "prompt": "Return a short result.",
  "SourceSessionID": "2026-10-14T12-02-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b"
}
```

- `title` (string, optional). Trimmed. Empty becomes `Background task`.
- `prompt` (string, required). Trimmed. Empty is rejected. The body is one JSON object of at most 131072 bytes.
- `SourceSessionID` (string, optional). Stored as sent and returned as `source_session_id`. Note the request key is `SourceSessionID` (any letter case), not `source_session_id`.
- Optional worker and worktree fields: `visible` (boolean), `project_id` (string), `cwd` (string), `agent` (string), `model` (string), `worktree` (boolean, provisions a Core-managed git worktree for the task; refused with `400` on folderless or non-git projects), `base_ref` (string), and `branch` (string). When any of these are provided, the task runs as a project/directory worker (visible when `visible: true`, unlisted otherwise). Other fields are ignored.

Response: `202`

```json
{
  "id": "bot_0123456789abcdef0123456789abcdef",
  "session_id": "2026-10-14T12-07-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b",
  "title": "Quick research",
  "prompt": "Return a short result.",
  "source_session_id": "2026-10-14T12-02-00_3f1c2a90-7b6e-4d11-8a55-0c1e2d3f4a5b",
  "provider_id": "provider-b",
  "model": "model-b",
  "model_pinned": true,
  "status": "queued",
  "created": "2026-10-14T12:07:00Z",
  "updated": "2026-10-14T12:07:00Z"
}
```

`provider_id`, `model`, and `model_pinned` are omitted when no task model is pinned. `source_session_id` is omitted when the request did not send one. Refetch `GET /v1/bot` for `running`, `completed`, `failed`, `paused`, and `cancelled`.

Errors:

- `400` task prompt is required. Also for a body that is not JSON or is larger than 131072 bytes.
- `500` the task or its conversation could not be created

Events: `bot.changed` when the task is recorded and again each time its status changes. `sessions.changed` for the new task conversation, and for the main chat when this call creates it. The run then emits `session.run_started`, `session.task`, `session.messages`, and `session.run_finished` on the task conversation.

### POST /v1/bot/tasks/{id}/{action}

Auth: any key
Effect: Pauses, resumes, or stops one background task. Pause and resume require a live run on the task's conversation. Stop cancels a live run, and also cancels a task that is still pending after the live run is gone.

Path: `id` task id. `action` is `pause`, `resume`, or `stop`.

Request: no body.

Response: `200`

```json
{ "ok": true }
```

Pause sets the task's `status` to `paused`. Resume sets it to `running`. Stop sets it to `cancelled`. The chat's `run_state` follows the live run (`pausing` while pause is still finishing in-flight work, then `paused`).

Errors:

- `404` unknown bot task action
- `404` bot task not found
- `409` task is no longer running. Pause or resume without a live run, or stop when nothing is live and no pending task remains. A task still `queued` that has not started its run returns this.
- `500` the run state or the task record could not be saved. The message `bot task not found` here means the task disappeared after the `404` check. If saving the task record fails, pause, resume, or stop has already been applied to the live run.

Events: `bot.changed`. Pause, resume, and stop also emit `session.task` for the task conversation. Stop of a live run also leads to `session.run_finished`.

### GET /v1/bot/supervisor/runs

Auth: any key
Effect: Lists the supervisor's runs, newest first. Read only.

Query:

- `run_ids` (optional) comma-separated run ids: only those runs, in that order; unknown ids are left out. `limit` and `before` are ignored then.
- `limit` (optional) 1 or more, default 20, at most 100.
- `before` (optional) a run id from an earlier page: the runs older than it.
- `session_id` (optional) a Bot chat: only the runs whose `origin_session_ids` name it (applied before the other parameters).

Response: `200`

```json
{
  "runs": [
    {
      "run_id": "turn_6f1c…",
      "supervisor_session_id": "2026-11-15T12-13-10_aca8…",
      "provider_id": "provider-a",
      "model": "model-fast",
      "status": "completed",
      "started_at": "2026-11-15T12:13:10.296Z",
      "finished_at": "2026-11-15T12:13:10.395Z",
      "triggers": ["check_due"],
      "agenda_ids": ["ag_18dcfdca959ed51d"],
      "target_session_ids": ["2026-11-15T12-17-16_18f8…"],
      "tools": ["bot_radar", "bot_agenda"],
      "input_tokens": 5120,
      "output_tokens": 96,
      "summary": "tests are running, look again later",
      "outbox": false,
      "pruned": false,
      "target_tasks": [
        { "task_id": "bot_3c1f…", "title": "Run the tests", "session_id": "2026-11-15T12-14-02_77ab…", "hidden": true }
      ],
      "origin_session_ids": ["2026-11-15T12-01-44_5d02…"]
    }
  ],
  "next_before": "turn_6f1c…"
}
```

A run is one turn of the supervisor session (or of a rotated one Core still keeps); `run_id` is that turn's id (`turn.id` on its records). `provider_id` and `model` (omitted when unknown) name the model that answered the run. `status` is the turn's (`running` while it runs). `triggers` are the kinds of the inbox events it took (`run_settled`, `task_attention`, `check_due`, `owner_resumed`); `agenda_ids` and `target_session_ids` the items they name and those items' target conversations; `tools` the tool calls in order. `summary` is the stage the run recorded with `bot_agenda`, else the last thing it said, at most 240 characters. `outbox` is true when it told the owner with `bot_outbox`. `target_tasks` are the Bot tasks and Tasks its events, items and `bot_task` calls name that Core still knows: `title`, and `session_id`, the conversation to open (a Bot task's, or a Task's latest attempt; omitted when there is none). `hidden` is true for a hidden Bot task's conversation, which is not in the conversation list and opens as a Bot task. `[]` when none, and for a pruned run. `origin_session_ids` are the Bot chats (main, channel, side or Coordinator chat) whose agenda items the run took up, each item's `origin_session_id` as the agenda has it now; `[]` when none (a run about no item, or items no longer in the agenda). A run whose supervisor session was deleted after rotation comes from its main-chat notice row (see Supervisor) with `pruned: true`; runs that left no row are gone then. `next_before` is present when older runs remain.

Errors:

- `400` limit must be a positive number
- `404` run not found (`before` is not a listed run)

### GET /v1/bot/supervisor/runs/{run_id}

Auth: any key
Effect: One supervisor run with what it did. Read only.

Response: `200`

```json
{
  "run": { "run_id": "turn_6f1c…", "pruned": false },
  "events": [{ "kind": "check_due", "agenda_ids": ["ag_18dcfdca959ed51d"], "at": "2026-11-15T12:13:10Z" }],
  "records": []
}
```

`run` has the shape of a `GET /v1/bot/supervisor/runs` entry. Runs whose rows are only in a main chat `/new` set aside are found too. `events` are the inbox events the run took. `records` are its transcript records, the same shape as `records` of `GET /v1/sessions/{id}`. A pruned run has `[]` for both.

Errors:

- `404` run not found

### POST /v1/bot/agenda/{id}/cancel

Auth: admin
Effect: Cancels one open item of the Bot's supervision agenda, as the owner (the same change as the Bot's `bot_agenda` cancel in a turn the owner started). The item stays in the agenda as `cancelled`; its targets are not touched.

Request: no body.

Response: `200`

```json
{ "item": { "id": "ag_0123456789abcdef", "status": "cancelled" } }
```

`item` is the whole saved item, the shape of a `GET /v1/bot` `agenda` entry (shortened above).

Errors:

- `403` administrator key required
- `404` agenda item not found
- `409` the item is already `completed` or `cancelled`

Events: `bot.changed`.

### POST /v1/bot/agenda/{id}/check

Auth: admin
Effect: Runs an active item's follow-up now, as when its `next_check_at` falls due: its pre-check runs first when it has one, and the background supervisor is woken with a `check_due` event unless the pre-check output is unchanged. An item without a pre-check always wakes the supervisor. An owner check never counts against the item's automatic-wake limit, and an unchanged pre-check leaves `next_check_at` as it was (only an item that had one moves it on).

Request: no body.

Response: `200`

```json
{ "outcome": "queued", "item": { "id": "ag_0123456789abcdef", "status": "active" } }
```

- `outcome` is `queued` (the supervisor will look at the item) or `unchanged` (the pre-check found nothing new; no model request).

Errors:

- `403` administrator key required
- `404` agenda item not found
- `409` the item is not `active` (a `waiting_owner` item waits for the owner's answer in a Bot chat)
- `500` the check could not be queued

Events: `bot.changed`.

### GET /v1/bot/channels

Auth: admin
Effect: Lists every channel kind, configured or not (the primary's instance of each), every channel instance, plus the global display settings and each display view. Changes nothing. While a Feishu scan is running, poll this route: the scan does not emit an event.

Request: no body.

Response: `200`

```json
{
  "display": {
    "settings": {},
    "builtin": {
      "tool_progress": "all",
      "tool_progress_grouping": "accumulate",
      "show_reasoning": false,
      "reasoning_style": "code",
      "interim_assistant_messages": true,
      "long_running_notifications": true,
      "cleanup_progress": true,
      "tool_preview_length": 0,
      "tool_progress_command": false,
      "busy_input_mode": "steer",
      "followup_grace_seconds": 3
    }
  },
  "channels": [
    {
      "kind": "feishu",
      "configured": false,
      "enabled": false,
      "owner_bound": false,
      "display": {
        "override": {},
        "inherited": {
          "tool_progress": "new",
          "tool_progress_grouping": "accumulate",
          "show_reasoning": false,
          "reasoning_style": "code",
          "interim_assistant_messages": true,
          "long_running_notifications": true,
          "cleanup_progress": true,
          "tool_preview_length": 40,
          "tool_progress_command": false,
          "busy_input_mode": "steer",
          "followup_grace_seconds": 3
        },
        "effective": {
          "tool_progress": "new",
          "tool_progress_grouping": "accumulate",
          "show_reasoning": false,
          "reasoning_style": "code",
          "interim_assistant_messages": true,
          "long_running_notifications": true,
          "cleanup_progress": true,
          "tool_preview_length": 40,
          "tool_progress_command": false,
          "busy_input_mode": "steer",
          "followup_grace_seconds": 3
        }
      }
    },
    {
      "kind": "discord",
      "configured": false,
      "enabled": false,
      "owner_bound": false,
      "display": {
        "override": {},
        "inherited": {
          "tool_progress": "all",
          "tool_progress_grouping": "accumulate",
          "show_reasoning": false,
          "reasoning_style": "subtext",
          "interim_assistant_messages": true,
          "long_running_notifications": true,
          "cleanup_progress": true,
          "tool_preview_length": 40,
          "tool_progress_command": false,
          "busy_input_mode": "steer",
          "followup_grace_seconds": 3
        },
        "effective": {
          "tool_progress": "all",
          "tool_progress_grouping": "accumulate",
          "show_reasoning": false,
          "reasoning_style": "subtext",
          "interim_assistant_messages": true,
          "long_running_notifications": true,
          "cleanup_progress": true,
          "tool_preview_length": 40,
          "tool_progress_command": false,
          "busy_input_mode": "steer",
          "followup_grace_seconds": 3
        }
      }
    }
  ],
  "feishu": {
    "kind": "feishu",
    "configured": false,
    "enabled": false,
    "owner_bound": false
  },
  "instances": []
}
```

`feishu` is the same object as `channels` for `feishu`, including `display` and, when set, `registration`, `brand`, `app_id`, and `bot_name`. The example omits those repeated fields. A configured Discord object adds `bot_name`, `application_id`, `invite_url`, and, until claimed, `claim_code`. `state` and `error` appear while the connection is up.

Errors: none.

Events: none.

### PUT /v1/bot/channels

Auth: admin
Effect: Replaces the global display settings. Fields left out of `display` are cleared. Kind overrides are unchanged.

Request:

```json
{ "display": { "tool_progress": "verbose", "cleanup_progress": true } }
```

- The body is one JSON object of at most 65536 bytes, and its only field is `display`.
- `display` is one object of the display fields. Unknown fields are rejected. See Channels for types, allowed values, and which fields are global-only. A kind-only restriction does not apply here: `tool_progress_command` and `followup_grace_seconds` may be set.
- `{"display":{}}` clears every global setting.

Response: `200` the same object as `GET /v1/bot/channels`, after the save.

Errors:

- `400` expected {"display": {...}}
- `400` invalid display settings
- `400` tool_progress must be one of off, new, all, verbose, log
- `400` tool_progress_grouping must be one of accumulate, separate
- `400` reasoning_style must be one of code, blockquote, subtext
- `400` tool_preview_length must be between 0 and 100000
- `400` busy_input_mode must be one of interrupt, steer, queue
- `400` followup_grace_seconds must be between 0 and 60
- `500` the settings could not be saved

Events: none.

### PUT /v1/bot/channels/{kind}

Auth: admin
Effect: Sets up the primary's instance of a kind that is not configured yet (creating the instance, bound to the primary), replaces credentials on a configured instance when `replace: true` is passed, switches a configured one on or off, or replaces its display override. A setup or credential replacement and a display change cannot be in the same body. The display override applies whether or not the kind is configured, and it survives deleting the credentials.

Path: `kind` is `feishu` or `discord`.

Request:

Feishu setup (or credential replacement with `replace: true` on a configured instance). Unknown fields are rejected. The body is at most 131072 bytes.

```json
{
  "brand": "feishu",
  "app_id": "cli_example",
  "app_secret": "...",
  "enabled": true,
  "replace": false
}
```

- `brand` (string, optional). `feishu` or `lark`. Omitted is stored as `feishu`. Lark makes Core's own messages in this channel English; Feishu uses Chinese.
- `app_id` and `app_secret` (strings, required). Trimmed. The secret is stored and never returned.
- `enabled` (bool, optional). Omitted or true connects immediately on initial setup; on `replace: true`, omitting `enabled` preserves the current enabled state. False stores the credentials disconnected.
- `replace` (bool, optional). Must be `true` to update credentials on an already-configured instance (omitted/false returns `409`). When replacing credentials for the same `brand` and `app_id`, the bound owner is preserved; switching to a different app issues a new `claim_code`. Passing `replace: true` on an unconfigured instance returns `404`.

Discord setup (or credential replacement with `replace: true` on a configured instance). Unknown fields are rejected.

```json
{ "token": "...", "enabled": true, "replace": false }
```

- `token` (string, required). Surrounding whitespace is removed, and a leading `Bot ` prefix is removed regardless of letter case. The token is stored and never returned. Discord is asked who the bot is; the response then carries `bot_name`, `application_id`, and `invite_url`.
- `enabled` and `replace` (bool, optional). Same meaning as for Feishu; rotating the token for the same `application_id` preserves the bound owner, while switching to a different bot issues a new `claim_code`.

Switch, only when that kind is configured. The body is exactly this one field:

```json
{ "enabled": false }
```

`enabled` must be a JSON boolean. Sending the current value is a success and changes nothing.

Display, configured or not. This replaces the kind's whole override. `{}` deletes it. `tool_progress_command` and `followup_grace_seconds` are rejected.

```json
{ "display": { "tool_progress": "off" } }
```

Display beside the switch, only when the kind is configured. The display is saved first, then the switch. The body has exactly these two fields:

```json
{ "enabled": false, "display": { "tool_progress": "new" } }
```

The credential check waits up to 15 seconds. A manual setup returns a new `claim_code`.

Response: `200` that kind's object, the same shape as one element of `channels` from `GET /v1/bot/channels`.

Errors:

- `404` unknown channel
- `404` this channel is not configured. `{"enabled": true}` or `{"enabled": false}` alone, before setup.
- `400` invalid settings request. Not a JSON object, a body larger than 131072 bytes, or a setup body with an unknown field or a wrong JSON type.
- `400` "display" goes alone or beside "enabled" of a configured channel
- `400` enabled must be true or false
- `400` invalid display settings
- `400` tool_progress must be one of off, new, all, verbose, log
- `400` tool_progress_grouping must be one of accumulate, separate
- `400` reasoning_style must be one of code, blockquote, subtext
- `400` tool_preview_length must be between 0 and 100000
- `400` busy_input_mode must be one of interrupt, steer, queue
- `400` followup_grace_seconds must be between 0 and 60
- `400` tool_progress_command is a global setting
- `400` followup_grace_seconds is a global setting
- `400` app_id, app_secret and brand (feishu or lark) are required
- `400` Feishu rejected these credentials: `<reason>`. Credentials and URL query strings are removed from the reason.
- `400` token is required
- `400` Discord rejected this token: `<reason>`
- `409` a Feishu bot is already connected; disconnect it first
- `409` a Discord bot is already connected; disconnect it first
- `409` another channel instance already uses this Feishu app
- `409` another channel instance already uses this Discord bot
- `500` a claim code could not be created, the credentials or the display could not be saved, or the switch failed. If the display was saved and the switch then failed, the new display is already in place.

Events: none.

### DELETE /v1/bot/channels/{kind}

Auth: admin
Effect: Disconnects the primary's instance of that kind, deletes its stored credentials and removes the instance. The primary keeps its channel chat of that kind: an app set up again continues it, and a turn running there finishes with its answer kept in the chat. The app or bot on Feishu, Lark, or Discord is left in place. A Feishu scan in progress is cancelled. The display override is kept.

Path: `kind` is `feishu` or `discord`.

Request: no body.

Response: `200` that kind's object, with `configured` false and `enabled` false. Deleting a kind that was not configured is the same success.

Errors:

- `404` unknown channel
- `500` the credentials could not be deleted

Events: none.

### POST /v1/bot/channels/{kind}/registration

Auth: admin
Effect: Starts Feishu or Lark scan-to-create for the primary's Feishu instance, creating the instance (bound to the primary) when there is none. Any scan already in progress on that instance is cancelled and replaced. The new app uses the instance's Bot's saved name, or `Gyres Bot` when the name is empty, and the description `Your persistent local assistant.` (not the Bot profile description). The owner can edit that name and description on the scan page. On success the scanning user is the owner, `configured` becomes true, and `registration` disappears. Poll `GET /v1/bot/channels` for the link and the result. Discord has no scan.

Path: `kind` is `feishu` for this flow. `discord` is rejected.

Request: no body.

Response: `202` the Feishu channel object, as soon as the QR link is known, the attempt has failed, the attempt has finished, or 10 seconds have passed. The scan itself is abandoned 11 minutes after it starts.

```json
{
  "kind": "feishu",
  "configured": false,
  "enabled": false,
  "owner_bound": false,
  "registration": {
    "state": "waiting",
    "url": "...",
    "expires_at": "2026-10-14T12:12:00+08:00"
  }
}
```

`url` is the platform's link; the example shows it as `...`. Before the link arrives, `registration` is `{"state":"waiting"}`. On failure within the wait, `state` is `failed`, `error` is the reason, and `url` is omitted. If the scan finishes successfully within the wait, the body is the configured channel with no `registration`, `owner_bound` true, and `brand`, `app_id`, and `bot_name` set. `brand` is `lark` when the scanning tenant is Lark, otherwise `feishu`.

Errors:

- `404` unknown channel
- `404` no registration flow for this channel
- `409` a Feishu bot is already connected; disconnect it first
- `503` channels are not running

Events: none.

### DELETE /v1/bot/channels/{kind}/registration

Auth: admin
Effect: Cancels Feishu scan-to-create, if one is in progress, and returns the Feishu channel. Cancelling when nothing is in progress is a success. Discord has no scan.

Path: `kind` is `feishu` for this flow. `discord` is rejected.

Request: no body.

Response: `200` the Feishu channel object, with no `registration`.

Errors:

- `404` unknown channel
- `404` no registration flow for this channel

Events: none.

### GET /v1/bot/channel-instances

Auth: admin
Effect: Lists every channel instance, in the order they were created. Changes nothing.

Request: no body.

Response: `200` `{"instances": [...]}`, each element the same object as in `instances` of `GET /v1/bot/channels`.

Errors: none.

Events: none.

### POST /v1/bot/channel-instances

Auth: admin
Effect: Creates a channel instance that is not set up yet, bound to a Bot. Set it up afterwards with `PUT /v1/bot/channel-instances/{id}` (the same bodies as `PUT /v1/bot/channels/{kind}`) or, for Feishu, with its registration route.

Request:

```json
{"kind": "feishu", "bot_id": "bot-9d2e4c61a0b3f785"}
```

`bot_id` may be omitted: the instance talks to the primary.

Response: `201` the instance object, `configured` false.

```json
{
  "id": "feishu-1a2b3c4d",
  "kind": "feishu",
  "bot_id": "bot-9d2e4c61a0b3f785",
  "configured": false,
  "enabled": false,
  "owner_bound": false
}
```

The example omits `display`.

Errors:

- `400` invalid channel instance request
- `400` unknown channel (the kind)
- `404` bot not found
- `409` this Bot already has an app of this kind
- `500` the channel list cannot be read or saved

Events: none.

### GET /v1/bot/channel-instances/{id}

Auth: admin
Effect: Returns one instance. Changes nothing.

Request: no body.

Response: `200` the instance object.

Errors:

- `404` unknown channel instance

Events: none.

### PUT /v1/bot/channel-instances/{id}

Auth: admin
Effect: As `PUT /v1/bot/channels/{kind}`, for this instance: sets it up while it is not configured, switches it on or off, or replaces its display override.

Request: the same bodies as `PUT /v1/bot/channels/{kind}`, for the instance's kind.

Response: `200` the instance object.

Errors: as `PUT /v1/bot/channels/{kind}`, and `404` unknown channel instance.

Events: none.

### DELETE /v1/bot/channel-instances/{id}

Auth: admin
Effect: Disconnects the instance, deletes its stored credentials and removes it from the list. Its Bot keeps its channel chat of that kind: a later app of the kind for that Bot continues it, and a turn running there finishes with its answer kept in the chat. The app or bot on the platform is left in place. A Feishu scan in progress is cancelled.

Request: no body.

Response: `200` the kind's object with `configured` false (no `id`).

Errors:

- `404` unknown channel instance
- `500` the credentials or the channel list could not be saved

Events: none.

### PUT /v1/bot/channel-instances/{id}/bot

Auth: admin
Effect: Binds the instance to another Bot. Its running turn stops and the messages waiting behind it are dropped; the earlier Bot keeps its channel chat, set aside; the new Bot's channel chat starts with the next message. Binding to the Bot it already talks to changes nothing.

Request:

```json
{"bot_id": "bot-9d2e4c61a0b3f785"}
```

An empty `bot_id` is the primary.

Response: `200` the instance object.

Errors:

- `400` invalid binding request
- `404` unknown channel instance
- `404` bot not found
- `409` this Bot already has an app of this kind
- `500` the channel list could not be saved

Events: none.

### POST /v1/bot/channel-instances/{id}/registration

Auth: admin
Effect: As `POST /v1/bot/channels/{kind}/registration`, for this Feishu instance. The new app is named after the instance's Bot.

Request: no body.

Response: `202` the instance object.

Errors: as `POST /v1/bot/channels/{kind}/registration`, and `404` unknown channel instance.

Events: none.

### DELETE /v1/bot/channel-instances/{id}/registration

Auth: admin
Effect: As `DELETE /v1/bot/channels/{kind}/registration`, for this instance.

Request: no body.

Response: `200` the instance object, with no `registration`.

Errors: `404` unknown channel instance, `404` no registration flow for this channel.

Events: none.

## Inbound webhooks

Inbound webhooks let external services push events directly to Core over HTTP/HTTPS or an owner-managed reverse proxy/tunnel without polling. No inbound endpoints are open by default; an administrator creates each endpoint explicitly.

Each endpoint has its own isolated secret (`gyw_…`). That secret works only on `POST /v1/webhooks/{id}` and is refused with `403` on every other route. Conversely, `POST /v1/webhooks/{id}` refuses every access key, peer key, hook token, and host credential with `403`. Secrets are returned once on create and rotate, never on list or update, and are stripped from export packages (imported endpoints stay disabled until rotated).

Every inbound webhook object:

- `id` (string): `wh_` plus 16 lowercase hex characters.
- `name` (string): display label (1–100 characters).
- `enabled` (bool): disabled endpoints refuse deliveries with `403`.
- `target` (string): `supervisor` (enqueue into the Bot supervisor inbox) or `task` (trigger an attempt of a standalone Task).
- `agenda_id` (string, optional): when `target` is `supervisor`, the supervision agenda item to associate with deliveries; omitted when unbound.
- `task_id` (string, optional): when `target` is `task`, the standalone Task id to advance.
- `auth_mode` (string): `hmac_or_bearer` (default), `hmac`, or `bearer`.
- `has_secret` (bool): true when an active secret is stored; false after an import until rotated.
- `inbound_path` (string): `/v1/webhooks/<id>`.
- `created_at` and `updated_at` (strings, UTC RFC3339).
- `last_delivery_at` (string, UTC RFC3339, optional) and `delivery_count` (int, optional): delivery counters.

### GET /v1/bot/webhooks

Auth: admin
Effect: Lists configured inbound webhook endpoints without their secrets. Sends `Cache-Control: no-store`. Changes nothing.

Request: no body.

Response: `200` `{"webhooks": [...]}`. When the stored file was damaged at startup, includes `"error"`.

Errors:

- `403` administrator key required (first user only)
- `503` inbound webhooks are not available

Events: none.

### POST /v1/bot/webhooks

Auth: admin
Effect: Creates an inbound webhook endpoint, generates its per-endpoint secret, saves the configuration, and returns the secret once. Sends `Cache-Control: no-store`.

Request:

```json
{
  "name": "GitHub CI",
  "target": "supervisor",
  "agenda_id": "ag_1a2b3c4d5e6f7081",
  "auth_mode": "hmac_or_bearer",
  "enabled": true
}
```

`target` defaults to `supervisor`; `auth_mode` defaults to `hmac_or_bearer`; `enabled` defaults to `true`. For `target: "task"`, supply `task_id` naming an existing standalone Task and omit `agenda_id`.

Response: `201` `{"webhook": {...}, "secret": "gyw_..."}`.

Errors:

- `400` invalid webhook request, unknown `agenda_id` or `task_id`, non-standalone Task, invalid `target` or `auth_mode`, or endpoint limit reached (50)
- `403` administrator key required (first user only)
- `503` inbound webhooks are not available

Events: `bot.changed`.

### PUT /v1/bot/webhooks/{id}

Auth: admin
Effect: Updates an inbound webhook endpoint's name, target binding, authentication mode, or enabled switch. Enabling an endpoint without an active secret (such as after import) is refused until rotated. Sends `Cache-Control: no-store`.

Request: JSON object with any subset of `name`, `enabled`, `target`, `agenda_id`, `task_id`, and `auth_mode`.

Response: `200` `{"webhook": {...}}` (never includes `secret`).

Errors:

- `400` invalid update or enabling without an active secret
- `403` administrator key required (first user only)
- `404` webhook not found
- `503` inbound webhooks are not available

Events: `bot.changed`.

### DELETE /v1/bot/webhooks/{id}

Auth: admin
Effect: Revokes and deletes an inbound webhook endpoint immediately. Sends `Cache-Control: no-store`.

Request: no body.

Response: `200` `{"deleted": true, "id": "wh_..."}`.

Errors:

- `403` administrator key required (first user only)
- `404` webhook not found
- `503` inbound webhooks are not available

Events: `bot.changed`.

### POST /v1/bot/webhooks/{id}/rotate

Auth: admin
Effect: Replaces the endpoint's secret with a newly generated one, immediately invalidating the previous secret, and returns the new secret once. Sends `Cache-Control: no-store`.

Request: no body.

Response: `200` `{"webhook": {...}, "secret": "gyw_..."}`.

Errors:

- `403` administrator key required (first user only)
- `404` webhook not found
- `503` inbound webhooks are not available

Events: `bot.changed`.

### POST /v1/webhooks/{id}

Auth: none (endpoint-isolated Bearer secret and/or HMAC-SHA256 signature only; never accepts access keys, peer keys, hook tokens, or host credentials)
Effect: Verifies the endpoint's own credential against the raw request body (at most 256 KiB), extracts an idempotency key (`X-GitHub-Delivery`, `Idempotency-Key`, or a 5-minute window SHA-256 fallback), persists the deduplicated delivery, scrubs secrets and wraps the clipped payload inside untrusted external data boundaries, and returns `202` immediately without waiting for any model turn.

Supported authentication headers (constant-time verified according to `auth_mode`):

- `Authorization: Bearer <secret>` (when `auth_mode` is `bearer` or `hmac_or_bearer`)
- `X-Hub-Signature-256: sha256=<hex>` — HMAC-SHA256 of the raw body using `<secret>` (when `auth_mode` is `hmac` or `hmac_or_bearer`)
- `X-Gyres-Signature-256: sha256=<hex>` — HMAC-SHA256 of the raw body, or of `<X-Gyres-Timestamp>.<raw body>` when `X-Gyres-Timestamp` (Unix seconds or RFC3339, within ±5 minutes) is present

Request: arbitrary payload up to 256 KiB. Optional metadata headers: `X-GitHub-Delivery`, `Idempotency-Key`, `X-GitHub-Event`, `X-Gyres-Event`, `X-Event-Type`, `X-Gyres-Timestamp`.

Response: `202`

```json
{
  "accepted": true,
  "duplicate": false,
  "delivery_id": "deliv-1",
  "target": "supervisor",
  "agenda_id": "ag_1a2b3c4d5e6f7081"
}
```

When `target` is `task`, `task_id` is included instead of `agenda_id`. Duplicate deliveries return `202` with `"duplicate": true`. For `supervisor` targets, concurrent deliveries while a supervisor turn is running coalesce in the durable inbox. For `task` targets, an attempt is launched asynchronously under unattended permissions; if the Task already has a running attempt, single-concurrency rules record a skip without starting a concurrent attempt.

Errors:

- `401` invalid signature, missing/invalid endpoint secret, or `X-Gyres-Timestamp` outside the ±5 minute replay window
- `403` Core access key or token presented, endpoint disabled, or endpoint has no active secret
- `404` webhook not found
- `405` method other than `POST`
- `409` bound standalone Task is no longer available
- `413` body exceeds 256 KiB
- `503` tasks are not available (for `task` targets)

Events: `bot.changed` (on non-duplicate delivery).
