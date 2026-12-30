# Changelog

Breaking changes to the client interface (HTTP endpoints, request and response
fields, events, auth levels), newest first, with what a frontend must change.
Additions are not listed; they never break a client that ignores unknown
fields.

Every entry raises `api_version` (reported by `GET /v1/version`) by one.
A frontend built for `api_version` N works with a Core that reports N. When
Core reports a higher number, read the entries above N here.

Each entry:

    ## api_version N (Gyres X.Y.Z)

    - What changed (endpoint, field or event).
      Migration: what a client must do.

## api_version 11 (Gyres 1.10.0)

- `POST /v1/memory/proposals/{id}` and the `state.proposals` field on `GET /v1/memory` and `PUT /v1/memory` are gone. Background memory reviews now apply `add`, `replace`, and `remove` directly, backed by rolling 10-version full-file snapshots.
  Migration: stop calling `POST /v1/memory/proposals/{id}` or reading `state.proposals`; use `GET /v1/memory/user/history`, `GET /v1/memory/memory/history`, `POST /v1/memory/user/rollback`, and `POST /v1/memory/memory/rollback` (and the equivalent `/v1/projects/{project}/memory/{history,rollback}` routes) to inspect diffs and roll back changes.
- `POST /v1/bot/memory/changes/{id}/undo`, `POST /v1/bots/{id}/memory/changes/{change}/undo`, and the `changes` field on `GET`/`PUT /v1/bot/memory` and `GET`/`PUT /v1/bots/{id}/memory` are gone.
  Migration: stop calling the per-change undo routes or reading `changes`; use `GET`/`POST /v1/bot/memory/{history,rollback}` and `GET`/`POST /v1/bots/{id}/memory/{history,rollback}` instead.
- All memory targets (`user`, `memory`, project memory `max_chars`, and Bot-written rules) now share a unified hard limit of 8,000 Unicode characters.
  Migration: update client character-limit counters and validation to 8,000.
- `state.config.interval` is removed from `GET /v1/memory` and `PUT /v1/memory` (legacy `PUT` bodies containing `config.interval` are ignored harmlessly). Background reviews now trigger via a 3-minute idle debounce, pre-compaction flush, `/new`, archive, and (when skill learning is enabled) 20 accumulated tool calls instead of a turn-count interval.
  Migration: stop reading or rendering `config.interval` in memory settings.

## api_version 10 (unreleased)

- `GET /v1/bot` now reports `side_chat_branches: false`, and `POST /v1/bot/chats`
  with a non-null `from` object now answers `400` (`turn branching has been
  replaced by companion side chats`). Existing branched side-chat lanes remain
  readable, listed, and deletable.
  Migration: stop offering per-message turn branching through `POST /v1/bot/chats`
  with `from`; open companion observer side chats through `POST /v1/sessions`
  with `observes` instead, and list a conversation's companion side chats with
  `GET /v1/sessions?observes=<session_id>`.

## api_version 9 (unreleased)

- The external artifact integration endpoints (`GET /v1/open-artifact/status`,
  `POST /v1/sessions/{id}/open-artifact/view`,
  `GET /v1/sessions/{id}/open-artifact/wake-drafts`,
  `DELETE /v1/sessions/{id}/open-artifact/wake-drafts/{draft}`,
  `GET /v1/open-artifact/proxy/{token}/{path...}`, and
  `POST /v1/open-artifact/proxy/{token}/{path...}`) and event types
  (`open_artifact.open`, `open_artifact.wake_draft`) are gone.
  Migration: stop requesting those routes or listening for those events; use
  the built-in artifact list (`GET /v1/sessions/{id}/artifacts`,
  `session.artifacts`) and file preview (`POST /v1/sessions/{id}/preview`,
  `GET /v1/preview/{token}/{path...}`) instead.

## api_version 8 (Gyres 0.135.0)

- `GET /v1/local-agents/{agent}/account-usage` now answers `403` to a
  non-administrator key when that agent's `allow_members` is false (the
  default). It used to answer any key.
  Migration: with an ordinary access key, treat `403` as "no account data
  for this agent" and hide its quota, or ask an administrator to turn on
  `allow_members` for the agent.

## api_version 7 (Gyres 0.132.0)

- `PUT /v1/sessions/{id}/settings` in a project's Coordinator chat: `target`
  `bot` and `task` now change the project's lead Bot (the chat's own Bot),
  no longer the primary Bot, and that chat's `bot.bot_model` and
  `bot.task_model` are the lead's. A Bot without a model of its own now
  follows the Settings default instead of the primary's Bot model, in its
  chats and in the tasks handed to it.
  Migration: to change the primary's models, use `PUT /v1/bot` or a chat of
  the primary; read whether a Bot chat follows the default from
  `bot.follows_default`.

## api_version 6 (Gyres 0.128.0)

- `GET /v1/provider-settings` and the `PUT` response no longer return a
  provider's `api_key`; each provider has `has_key` instead. On `PUT`, an
  empty or missing `api_key` keeps the stored key, and `clear_api_key: true`
  removes it.
  Migration: show `has_key` instead of the key; send `api_key` only when the
  owner typed a new one; send `clear_api_key` to remove it; for
  `POST /v1/provider-settings/fetch` of a saved provider send `provider_id`.

## api_version 5 (Gyres 0.126.0)

- `GET /v1/external-summary` is gone. It summarised this Core's live
  external-agent conversations (counts and a short list) for another host's
  status view; no current client called it.
  Migration: stop requesting the route; use `GET /v1/sessions` and the event
  stream on the Core you are connected to.

## api_version 4 (Gyres 0.97.6)

- `POST /v1/skills/preview` is gone; `POST /v1/skills/inspect` (admin)
  lists every skill bundle of a URL: a raw `SKILL.md`, a GitHub repository,
  tree, blob or raw URL, or a zip / tar.gz archive. `POST /v1/skills/install`
  now takes `bundles`, `expected_digests` (path → digest) and `replace`
  instead of `expected_digest`, writes whole bundles and returns
  `installed` (a list) instead of `skill`.
  Migration: inspect, let the owner choose bundles, then install them with
  the digests from the inspection.
- `POST /v1/skills/uninstall` removes the whole bundle when its history keeps
  every file, and returns `removed_bundle`.
  Migration: none needed; show the new field if useful.

## api_version 3 (Gyres 0.97.0)

- Run stream event `claude_activity` is renamed `agent_activity` and is now
  sent by Codex and Grok conversations too (their own subagents), with the
  same fields. A Codex or Grok task leaves out what that agent does not report
  (`tool_use_id`, and for Codex `subagent_type`).
  Migration: handle `agent_activity` as you handled `claude_activity`; keep
  accepting `claude_activity` for Cores before 0.97.0.

## api_version 2 (Gyres 0.89.0)

- `GET`/`PUT /v1/bot`: `channel_provider_id` and `channel_model` are gone,
  replaced by `bot_provider_id` and `bot_model`, the one model of every Bot
  chat (main, side and channel chats). The task model now falls back to it.
  Migration: read and write `bot_provider_id`/`bot_model`; Core fills them once
  from the main chat's saved model, else the old channel model.
- `GET`/`PUT /v1/sessions/{id}/settings` in a Bot chat: `settings` and
  `effective` are the Bot model, `channel_model` is gone and `bot` is new; a
  `PUT` there sets the Bot model for every Bot chat (or, with `target: "task"`,
  the task model).
  Migration: drop `channel_model`; treat a model switch in a Bot chat as a
  Bot-wide change.

## api_version 1 (the first Gyres release with `GET /v1/version`)

First published version of this spec. `GET /v1/version` is new; a Core that
answers it with `404` is older than this spec.
