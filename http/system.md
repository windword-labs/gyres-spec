# System

Status, identity, disk and process counters, model-usage records, the task-round cap, HTTPS, desktop and standalone updates, and the managed browser and code runtimes. These routes do not change a conversation.

JSON responses are `application/json`. A failed request uses the usual error body (`error` plus `failure`) except where an endpoint shows another body. Do not match on `error` text; branch on the HTTP status and, where an endpoint gives one, on `code`.

While Core is opening, `GET /health` answers `503` at once. Every other route in this file waits up to 10 seconds for Core to finish opening, then answers the same `503`: `code` is `core_starting`, `Retry-After` is `5`. That starting answer does not require an access key. While the data directory is unavailable or being moved, `GET /health`, `GET /v1/identity`, `POST /v1/identity/challenge`, `GET /v1/version`, `GET /v1/tls` and `POST /v1/tls/issue` keep their normal answers. Every other route here then answers the storage `503` (`storage_unavailable`, `storage_maintenance` or `storage_slow`).

Timestamps are UTC, RFC3339, and may include a fraction of a second.

### GET /health

Auth: none
Effect: Reports that this Core process is accepting requests. A `200` means the process is up. It does not mean the data directory is usable, and it does not mean HTTPS is on.

Request: no body.

Response: `200`

```json
{ "status": "ok" }
```

- `status` is the string `ok`.
- `X-Gyres-Core-Instance` is always set. It is an opaque token for this process, or an empty string when Core was not given one. A frontend can ignore it.
- `X-Gyres-Core-Mode` is set only when this Core has a build channel. The value is `production`, `develop` or `local`.
- The `503` returned while Core is still opening does not send these two headers and does not use this body.

Errors:

- `503` Core is still opening (`code` `core_starting`, `Retry-After: 5`). Retry. This route does not wait.

Events: none.

### GET /v1/browser-runtime

Auth: any key
Effect: Reports the managed browser on this Core host: whether it is installed, and how far a running install has got. Nothing is downloaded by this call.

Request: no body.

Response: `200`

```json
{
  "phase": "downloading",
  "percent": 30,
  "progress": "12/40 MB (30%)",
  "state": "installing",
  "supported": true,
  "binary": "/var/lib/gyres/browser/bin/agent-browser",
  "chrome": "/var/lib/gyres/browser/chrome/chrome",
  "version": "0.45.0",
  "log": "/var/lib/gyres/browser/install.log"
}
```

- `state` is `missing` (not installed), `installing`, `ready` or `error`. When the browser program and Chrome are both present and no install is running, the state is `ready` and `error` is cleared.
- `phase` is omitted when there is nothing to report. During an install it is one of `checking`, `binary`, `downloading`, `extracting`, `verifying` and `ready`. It is not saved across a restart: after a restart a ready browser omits `phase`.
- `percent` is 0–100 while a download reports a percentage, and is omitted when the size is unknown or a download is being retried.
- `progress` is a short progress string, such as `12/40 MB (30%)`, or `正在重新下载` while a download is retried. Omitted when empty.
- `error` is omitted when empty. On failure it is the install error. The text can name a path on the Core host.
- `supported` is true on macOS Apple silicon, Linux amd64, Linux arm64, Windows amd64 and Windows arm64.
- `binary` is the path of the browser program on the Core host. It is present even when the file is not there yet.
- `chrome` is the path of the Chrome executable. Omitted when none is published.
- `version` is the browser release this Core installs (`0.45.0`).
- `log` is the path of the install log on the Core host. It is present before the first install.
- The response is not `Cache-Control: no-store`. Poll this route while `state` is `installing`. An install gives up after 15 minutes and then `state` is `error`.

Errors:

- `503` the managed browser is not running in this Core. The body is only `{"error":"Browser unavailable"}`, with no `failure`.

Events: none.

### GET /v1/code-runtime

Auth: any key
Effect: Reports the managed code runtime (a pinned runtime used to run code) on this Core host. Nothing is downloaded by this call.

Request: no body.

Response: `200`

```json
{
  "state": "installing",
  "version": "1.4.4",
  "binary": "/var/lib/gyres/runtimes/bun/1.4.4/bun",
  "downloaded": 1048576,
  "total": 20971520
}
```

- `state` is `missing`, `installing`, `ready` or `error`. Core starts an install when it opens, on a host that supports it.
- `version` is the runtime release this Core installs (`1.4.4`).
- `binary` is the path of that runtime on the Core host.
- `error` is omitted when empty. After a failed install it holds the reason.
- `downloaded` is how many bytes of the archive have been written. `total` is the archive size in bytes, or `-1` when the download did not say a length. Both stay at `0` until a download starts, and are not cleared when `state` becomes `ready`. Use `state`, not these two numbers, to decide readiness.
- macOS (Apple silicon and Intel), Linux (x86-64 and arm64, glibc or musl) and Windows (x86-64 and arm64) can install this runtime. Other hosts come up with `state` `error`. On Windows `binary` ends in `bun.exe`.

Errors:

- `503` the code runtime is not running in this Core. The body is only `{"error":"code runtime unavailable"}`, with no `failure`.

Events: none.

### GET /v1/identity

Auth: any key
Effect: Reports which kind of access key this request used, whose it is, and where this Core can be reached. The response sends `Cache-Control: no-store`.

Request: no body.

Response: `200`

```json
{
  "role": "admin",
  "host": "studio",
  "instance_id": "0123456789abcdef0123456789abcdef",
  "addresses": [
    { "url": "https://core.example.com", "source": "https" },
    { "url": "http://192.0.2.10:15100", "source": "lan" },
    { "url": "http://127.0.0.1:15100", "source": "loopback" }
  ],
  "caller_loopback": false,
  "user_id": "owner",
  "user_name": "Owner",
  "key_name": "Work laptop",
  "other_users": true
}
```

- `user_id` and `user_name` are the Core user the key belongs to. The first user of every Core has the id `owner`; other users have 24 lowercase hex characters. `key_name` is the key's own label. Each is an empty string when it cannot be read. Older Cores omit them.
- `other_users` is `true` when the Core has users besides the key's own, `false` otherwise or when the users cannot be read. It names no user and gives no count; a client shows the current user's name when it is `true`. Older Cores omit it.
- `role` is `admin` when the key is an administrator key, and `user` for every other accepted key.
- `host` is the operating-system hostname of the Core machine. It is an empty string when that name cannot be read.
- `instance_id` is 32 lowercase hex characters, stable for this Core's home across restarts. Clients that know several addresses use it to recognise one machine. It is an empty string when it cannot be stored.
- `addresses` is never null. Each `url` is an origin a client can use, and `source` says why it is listed. Order, with duplicates removed:
  1. `https` — the HTTPS address, only while HTTPS state is `active` or `renewal_failing`. The port is omitted when it is 443.
  2. `listen` — `http://` plus the HTTP bind address and port, only when HTTP is bound to one non-loopback IPv4 address.
  3. `lan` — one `http://<ipv4>:<port>` for each up, non-loopback IPv4 address, only when HTTP listens on every interface. Private addresses come first.
  4. `loopback` — `http://127.0.0.1:<http port>`, always.
- Only IPv4 is listed, apart from the HTTPS URL, which uses the configured domain. If the machine's addresses cannot be listed, the `lan` entries are skipped and `loopback` remains.
- `caller_loopback` is `true` when the request's direct TCP peer is a loopback address (`127.0.0.0/8` or `::1`), so the caller runs on the Core machine. A request with forwarding headers (`Forwarded`, `X-Forwarded-For` and the like) or one tunnelled through the Gyres relay is always `false`; forwarded addresses are never read. A request from this machine to a LAN address arrives from that address and is also `false`. Older Cores omit the field.

Errors: none.

Events: none.

### GET /v1/network

Auth: admin
Effect: Reports this Core's HTTP listener settings (`listen_host`, `listen_port`) alongside its running listener values and available IPv4 network interfaces, the live `trusted_proxies` list, and the `integrations_url` OAuth broker setting. Sends `Cache-Control: no-store`.

Request: no body.

Response: `200`

```json
{
  "listen_host": "0.0.0.0",
  "listen_port": 15100,
  "effective_listen_host": "127.0.0.1",
  "effective_listen_port": 15100,
  "default_listen_port": 15100,
  "restart_required": true,
  "network_addresses": [{ "name": "en0", "host": "192.0.2.20" }],
  "trusted_proxies": ["127.0.0.1", "10.0.0.0/8"],
  "integrations_url": "",
  "effective_integrations_url": "https://integrations.gyres.app",
  "default_integrations_url": "https://integrations.gyres.app",
  "integrations_url_env_override": false
}
```

- `listen_host` and `listen_port` are the saved values in `config.json` (resolved to the channel default when unset); `effective_listen_host` and `effective_listen_port` are where this running Core process is currently listening. `restart_required` is `true` whenever saved and effective listener values differ.
- `network_addresses` lists up, non-loopback IPv4 interfaces on this host (`[]` when none).
- `trusted_proxies` lists the reverse-proxy IPs and CIDRs whose forwarding headers this Core trusts (`[]` when none).
- `integrations_url` is the saved custom OAuth broker origin (`""` when using `default_integrations_url`). `effective_integrations_url` is the live URL used by MCP managers; `integrations_url_env_override` is `true` when `GYRES_INTEGRATIONS_URL` overrides `config.json`.

Errors:

- `403` administrator key required

Events: none.

### PUT /v1/network

Auth: admin
Effect: Updates one or more host network settings in `config.json`: `listen_host`, `listen_port`, `trusted_proxies`, and/or `integrations_url`. `listen_host` and `listen_port` take effect when Core restarts (`restart_required` reports whether a restart is pending). `trusted_proxies` and `integrations_url` take effect immediately on the running Core without restarting (including active owner and per-user MCP managers). Sends `Cache-Control: no-store`.

Request:

```json
{
  "listen_host": "0.0.0.0",
  "listen_port": 15100,
  "trusted_proxies": ["127.0.0.1", "10.0.0.0/8"],
  "integrations_url": "https://integrations.example.com"
}
```

- All fields are optional, but at least one must be present; unknown fields are rejected.
- `listen_host` (string): `""` or `localhost` normalizes to `127.0.0.1`; accepts `127.0.0.1`, `0.0.0.0`, or an active IPv4 address on this host.
- `listen_port` (integer): `1` to `65535`; must not match the enabled HTTPS port.
- `trusted_proxies` (string array): `0` to `64` IP addresses or CIDRs (`[]` clears all); canonicalized and deduplicated preserving order.
- `integrations_url` (string): `""` resets to the default broker; otherwise an `http` or `https` origin with no credentials, path, query, fragment, or bind-all host.

Response: `200`, the same body as `GET /v1/network`.

Errors:

- `400` invalid request, no updatable field provided, invalid `listen_host`, invalid or conflicting `listen_port`, invalid `trusted_proxies`, or invalid `integrations_url`
- `403` administrator key required

Events: none.

### GET /v1/resources

Auth: any key
Effect: Reports this process and how much disk Core's files use. The disk figures are measured at most once every 30 seconds; the process figures are read on every call.

Request: no body.

Response: `200`

```json
{
  "sampled_at": "2026-10-14T12:00:00Z",
  "host": "studio",
  "os": "linux",
  "arch": "amd64",
  "home": "/var/lib/gyres",
  "data_dir": "/var/lib/gyres",
  "pid": 1234,
  "logical_cpus": 4,
  "go_version": "go1.25.0",
  "heap_bytes": 1000000,
  "go_reserved_bytes": 8000000,
  "goroutines": 40,
  "active_runs": 1,
  "uptime_seconds": 3600,
  "storage": {
    "measured_at": "2026-10-14T12:00:00Z",
    "bytes": 10,
    "files": 1,
    "partial": false,
    "skipped": 0,
    "categories": [
      {
        "id": "conversations",
        "bytes": 10,
        "files": 1,
        "home_bytes": 10,
        "data_bytes": 0,
        "home_files": 1,
        "data_files": 0,
        "moves": true
      }
    ]
  },
  "process": {
    "rss_bytes": 52428800,
    "cpu_percent": 1.5,
    "num_gc": 12,
    "last_gc_at": "2026-10-14T11:59:58Z",
    "open_files": 40,
    "open_files_limit": 10240
  },
  "system": {
    "load1": 1.2,
    "load5": 0.9,
    "load15": 0.7,
    "cpu_percent": 18.4,
    "memory_total_bytes": 17179869184,
    "memory_used_bytes": 10737418240,
    "memory_available_bytes": 6442450944
  },
  "active": { "conversations": 1, "subagents": 0, "scheduled": 0 },
  "space": {
    "data": { "free_bytes": 100000000000, "total_bytes": 500000000000, "level": "ok" },
    "home": { "free_bytes": 100000000000, "total_bytes": 500000000000, "level": "ok" },
    "same_volume": true,
    "checked_at": "2026-10-14T11:59:50Z"
  }
}
```

- `sampled_at` is when this response was built. `host` is the operating-system hostname, or empty when it cannot be read.
- `os` and `arch` name the Core host, such as `linux` and `amd64`, or `darwin` and `arm64`.
- `home` and `data_dir` are absolute paths on the Core host. They are equal when data has not been moved. `pid` is this process. `logical_cpus` is the number of logical CPUs. `go_version` is the Go runtime version. `heap_bytes` is the heap in use. `go_reserved_bytes` is memory reserved from the operating system. `goroutines` is the number of goroutines. `active_runs` is how many conversation runs are in this process now. `uptime_seconds` is whole seconds since this process started.
- `storage.measured_at` is when the disk scan ran. A call within 30 seconds of that time returns the same `storage` object, including a `partial` one. Wait until `measured_at` is 30 seconds old before expecting a new scan.
- `bytes` and `files` are logical sizes of regular files, counted once. Symlinks are not followed and are not counted. `partial` is true when the scan stopped early (2 seconds, 100,000 entries, or an entry that could not be read). `skipped` counts entries that were not measured: unreadable entries, symlinks and files that are not regular.
- `categories` contains only ids that have at least one counted file, largest `bytes` first, then `id` ascending. `home_bytes` / `home_files` are the part under `home`. `data_bytes` / `data_files` are the part under `data_dir` when that path is different; otherwise they are `0` and the whole total is in the home fields. A data directory inside the home is not counted twice.
- `id` is one of `conversations`, `browser`, `code`, `bot`, `runtimes`, `workspaces`, `memory`, `skills`, `plugins`, `visualizations`, `mcp`, `approvals`, `access`, `computer_use`, `logs`, `cache`, `backups`, `tasks`, `other`.
- `moves` is true for `conversations`, `workspaces`, `tasks`, `bot` and `code`: those follow the data location. Every other id stays with the home.
- `process`, `system`, `active` and `space` are read on every call and cost no disk walk; a client may poll them every few seconds. A field the operating system cannot give is `null`, never `0`.
- `process.rss_bytes` is this process's resident memory (Linux `/proc/self/statm`, macOS one `ps` call; `null` on Windows). `cpu_percent` is this process's CPU time (user plus system, `getrusage`) over the wall time since the previous call, where 100 is one full core; `null` on the first call after start and on Windows. `num_gc` and `last_gc_at` are the Go garbage collector's count and last run (`null` before the first). `open_files` counts this process's descriptors (`/proc/self/fd` on Linux, `/dev/fd` on macOS) and `open_files_limit` is the soft `RLIMIT_NOFILE`; both `null` on Windows.
- `system.load1`, `load5`, `load15` are the host load averages (Linux `/proc/loadavg`, macOS `vm.loadavg`); `null` on Windows. `system.cpu_percent` is overall host CPU utilization across all logical CPUs since the previous call, on a `0`–`100` scale (unlike `process.cpu_percent`, where `100` is one core); `null` on the first call after start, when no CPU ticks elapsed since the previous call, or when the operating system does not report host CPU ticks (such as Windows). `system.memory_total_bytes`, `memory_used_bytes` and `memory_available_bytes` are the host's physical memory totals in bytes (`used` plus `available` equals `total`; Linux reads `/proc/meminfo`, macOS reads `hw.memsize` and Mach VM statistics matching Activity Monitor's Memory Used); `null` when unavailable on the operating system.
- `active` splits `active_runs`: `subagents` are runs of subagent conversations, `scheduled` runs started by a schedule, `conversations` every other run (including Bot and external-agent runs). The three add up to `active_runs`.
- `space` is the object `GET /v1/storage` returns under `space` (free and total bytes of the data and home volumes, each with its `level` `ok`, `low` or `critical` by the same rule, see docs/storage.md). It is rechecked at most every 30 seconds (bounded by 2 seconds) and is `null` until a check has succeeded. Any key sees it.

Errors:

- `500` Core home unavailable

Events: none.

### GET /v1/resources/categories/{id}

Auth: administrator key
Effect: Lists the largest items of one storage category: the direct children of the category's folders under the home and, when it differs, the data root. Conversations are grouped by conversation (a transcript and its side files and folders). Uses the scan's rules (no symbolic links followed or counted, 2 seconds and 100,000 entries at most) and is cached for 30 seconds per category.

Request: no body. Query: `limit` (default `10`, at most `100`).

Response: `200`

```json
{
  "id": "conversations",
  "measured_at": "2026-10-14T12:00:00Z",
  "partial": false,
  "items": [
    {
      "name": "Check the server logs",
      "path": "data:sessions/2026-10-14T09-00-00_ab12",
      "bytes": 1048576,
      "files": 4,
      "conversation_id": "2026-10-14T09-00-00_ab12",
      "archived": false,
      "modified": "2026-10-14T11:00:00Z"
    }
  ]
}
```

- `id` is one of the ids `GET /v1/resources` lists under `storage.categories`.
- `items` are sorted by `bytes`, largest first (then `path`), and cut to `limit`. `path` is relative to the home (`home:`) or the data root (`data:`, only when the data root is not the home). `modified` is the newest file's modification time. `conversation_id` and `archived` are present only for conversations; `name` is the conversation's custom title when it has one, else its id.
- `cleanup` is present for `logs`, `cache`, `browser` and `code` when the matching `POST /v1/resources/cleanup` kind (`logs`, `cache`, `old_browsers`, `package_cache`) has something to delete: `{ "kind": "old_browsers", "bytes": 627048448 }`.
- `partial` is true when the walk stopped at its budget.

Errors:

- `400` `limit` is not a positive integer
- `403` not an administrator key
- `404` unknown category

Events: none.

### GET /v1/resources/cleanup

Auth: administrator key
Effect: Lists what Core can delete and rebuild without losing anything of the owner's. Conversations, workspaces, memory, skills, settings and keys are never listed; archived conversations and an old data location stay on `GET /v1/storage`.

Request: no body.

Response: `200`

```json
{ "items": [ { "kind": "logs", "bytes": 4096000, "volume": "home" } ] }
```

- `kind` is one of `logs` (rotated log files in `<home>/logs`, such as `core.log.1`; the files being written are kept), `cache` (everything in `<home>/cache`), `old_browsers` (managed browser builds in `<home>/browser/runtime-*` other than the one `runtime.json` records and the one `GYRES_BROWSER_EXECUTABLE` names) and `package_cache` (the run_code package cache `<data>/code/package-cache`). Only kinds with something to delete are listed.
- `volume` says which disk the bytes free: `home` or `data`.

Errors:

- `403` not an administrator key

Events: none.

### POST /v1/resources/cleanup

Auth: administrator key
Effect: Deletes one kind listed by `GET /v1/resources/cleanup`. Only direct children of the kind's folder are removed. The folder and every folder on the way to it must be real folders, not symbolic links; nothing is followed through a link (a link inside the folder is removed as a link).

Request:

```json
{ "kind": "logs" }
```

Response: `200`

```json
{ "kind": "logs", "freed_bytes": 4096000 }
```

- `freed_bytes` is the size of the regular files removed.

Errors:

- `400` invalid JSON, or a kind that is unknown or has nothing to delete now (including `old_browsers` when no browser in use is recorded)
- `403` not an administrator key
- `409` the kind is in use: a browser install is running (`old_browsers`) or a run_code execution is running (`package_cache`); or the data directory is moving (`storage_maintenance`)
- `503` storage maintenance or unavailable (the storage gate)

Events: none.

### GET /v1/resources/history

Auth: administrator key
Effect: Daily totals of Core's disk use. Core records the first complete storage scan (`GET /v1/resources`) of each local day in `<home>/storage-history.jsonl`, keeping the last 400 days recorded; days without a scan are absent.

Request: no body. Query: `days` (default `30`, at most `400`): how many of the most recent recorded days to return.

Response: `200`

```json
{ "days": [ { "day": "2026-10-14", "bytes": 10, "categories": { "conversations": 10 } } ] }
```

- `days` is oldest first. `bytes` and `categories` are the scan's totals (category ids as in `storage.categories`).

Errors:

- `400` `days` is not a positive integer
- `403` not an administrator key

Events: none.

### GET /v1/processes

Auth: administrator key
Effect: Lists the processes this Core started and still owns: external agents, the managed browser, MCP servers and code runs (run_code, exec_command, hooks). Never other processes on the machine. One `ps` call samples them; there is no stop action.

Request: no body.

Response: `200`

```json
{
  "sampled_at": "2026-10-14T12:00:00Z",
  "processes": [
    {
      "pid": 48213,
      "kind": "browser",
      "name": "agent-browser",
      "started_at": "2026-10-14T10:00:00Z",
      "cpu_percent": 3.4,
      "rss_bytes": 641728512,
      "children": 6
    },
    {
      "pid": 48300,
      "kind": "agent",
      "name": "Codex",
      "detail": "codex",
      "harness": "codex",
      "conversation_id": "2026-10-14T09-00-00_ab12",
      "title": "Check the server logs",
      "started_at": "2026-10-14T11:00:00Z",
      "cpu_percent": 0.2,
      "rss_bytes": 83886080
    }
  ]
}
```

- `kind` is `agent`, `browser`, `mcp` or `code`. `name` is the agent's label, `agent-browser`, the MCP server's executable, or `run_code` / `exec_command` / `hook`; `detail` is the executable's file name. `harness` is the agent's lowercase name. Command lines are never returned.
- `conversation_id` and `title` are present when the process was started for a conversation (`title` only when it has a custom title). `started_at` is when Core registered it. Sorted by `started_at`.
- `cpu_percent` and `rss_bytes` include the process's descendants, counted in `children` (absent when there are none). `cpu_percent` is `ps`'s figure (macOS: recent average; Linux: average since the process started). Both are `null` on Windows.

Errors:

- `403` not an administrator key

Events: none.

### GET /v1/task-limits

Auth: any key
Effect: Reads the global cap on how many model rounds a new task may run. The cap is off until someone saves one. A task already running keeps the cap it started with.

Request: no body.

Response: `200`

```json
{ "enabled": false, "max_turns": 100, "goal_max_continuations": 100, "revision": "5f1c0e9a3b7d2a4c6e8f0a1b" }
```

- `revision` identifies the saved values; a `PUT` may send it back to be refused when they changed meanwhile.

- `goal_max_continuations` caps a goal's automatic continuations ([goal](runs.md#goal)); `100` until someone saves another.
- `enabled` is false until a cap is turned on. While it is false, new tasks are not capped, and `max_turns` is still stored.
- `max_turns` is the stored cap. When no setting has been saved it is `100`. A new task is limited to this many model rounds only when `enabled` is true. One round is one model decision and its tool calls. A tighter limit asked for on a single task is kept; this setting never raises a task's own limit.

Errors:

- `500` the saved setting could not be read

Events: none.

### GET /v1/tls

Auth: admin
Effect: Reports HTTPS: whether it is on, the certificate that is being served, and any order waiting on the owner. Secrets are not included. The response sends `Cache-Control: no-store`.

Request: no body.

Response: `200`

```json
{
  "enabled": true,
  "state": "active",
  "https_url": "https://core.example.com",
  "host": "",
  "port": 443,
  "domain": "core.example.com",
  "source": "acme",
  "cert_file": "",
  "key_file": "",
  "acme": {
    "ca": "letsencrypt",
    "directory_url": "",
    "staging": false,
    "email": "owner@example.com",
    "challenge": "dns-01",
    "http01_port": 80,
    "dns_provider": "cloudflare"
  },
  "credentials": {
    "cloudflare.api_token": { "set": true },
    "eab.kid": { "set": false },
    "eab.hmac": { "set": false }
  },
  "certificate": {
    "issuer": "Example CA",
    "subject": "core.example.com",
    "names": ["core.example.com"],
    "not_before": "2026-10-01T00:00:00Z",
    "not_after": "2026-12-30T00:00:00Z",
    "serial": "0a1b2c3d",
    "staging": false
  },
  "last_attempt_at": "2026-10-01T00:00:00Z",
  "last_renewal_at": "2026-10-01T00:00:00Z",
  "next_renewal_at": "2026-12-01T00:00:00Z",
  "last_error": null,
  "listen_error": null,
  "pending": null,
  "propagation": "checked",
  "handshake_errors": 0
}
```

- `enabled` is whether HTTPS is turned on. `state` is decided in this order: `disabled` when it is off; `error` when the saved settings cannot be read or do not validate; then, for an ACME setup with no certificate yet, `waiting_owner` while a manual TXT record is waiting to be added, `issuing` while an order is running or has been asked for, `pending_issue` when no order has been asked for or the last problem was only a warning, otherwise `error`. With a certificate loaded: `listen_failed` when the HTTPS port is not open; `waiting_owner` again while a manual TXT record waits; `expired` when the certificate is outside its dates; `renewal_failing` for an ACME certificate whose latest problem is not a warning; otherwise `active`.
- `https_url` is `https://` plus `domain`, with `:<port>` only when `port` is not 443, while a certificate is loaded and the listener is up. Otherwise it is null. Identity lists this URL only in `active` and `renewal_failing`.
- `host` is the HTTPS bind address. An empty string means every interface. `port` is the HTTPS port; a saved `0` is reported as `443`.
- `domain` is the name on the certificate, lowercase, without a trailing dot.
- `source` is `files` (the owner's certificate files) or `acme`. `cert_file` and `key_file` are absolute paths when `source` is `files`, and empty otherwise. The key itself is never returned.
- `acme` is the stored ACME settings, present even for `files` (then its strings are empty and `staging` is false). `ca` is `letsencrypt`, `zerossl`, `googletrust` or `custom`; an empty `ca` means Let's Encrypt. `directory_url` is set only for `custom`, and is an `https://` URL with no user information, query or fragment. `staging` selects that authority's test directory. `email` is the account contact and is not a credential. `challenge` is `http-01` or `dns-01`. `http01_port` is omitted when unset, and unset means port 80; `0` means Core opens no port for the challenge. `dns_provider` is `cloudflare`, `alidns`, `tencentcloud` or `manual`, and is empty when the challenge is not `dns-01`.
- `credentials` says only whether a secret is stored (`set`). The secret is never returned. For `files` the object is empty. For ACME it always has `eab.kid` and `eab.hmac`. For `dns-01` it also has that provider's names: `cloudflare.api_token`; `alidns.access_key_id` and `alidns.access_key_secret`; `tencentcloud.secret_id` and `tencentcloud.secret_key`. `manual` adds none.
- `certificate` is null until a certificate is loaded. `issuer` and `subject` are the certificate's common names. `names` is the DNS names on the certificate (null when it has none). `serial` is lowercase hex. `staging` is true when the served certificate came from a test directory. `other_ca` is present and true only for an ACME certificate that was issued by a directory other than the one configured now; it keeps being served until a new order replaces it.
- `last_attempt_at` is when an order was last tried, or null. `last_renewal_at` and `next_renewal_at` are set for an enabled ACME configuration and are null when there is no time yet.
- `last_error` is null when there is no problem. Otherwise `code` and `message` describe it, `at` is when it was recorded, `warning` is true when the problem does not by itself stop a good certificate from being served (the name on the certificate does not match `domain`, or the order was cancelled), and `retry_at` is when Core will try again. `message` is Core's own text and never a credential. `code` is one of `files_unreadable`, `files_mismatch`, `files_expired`, `domain_mismatch`, `config_invalid`, `http01_port_denied`, `http01_port_busy`, `challenge_failed`, `dns_credentials`, `dns_zone_not_found`, `dns_propagation_timeout`, `dns_provider`, `manual_timeout`, `eab_required`, `eab_invalid`, `rate_limited`, `ca_unreachable`, `ca_timeout`, `ca_error`, `cancelled`, `store_failed`.
- `listen_error` is a short reason the HTTPS port could not be opened, or null.
- `pending` is null except during a manual TXT challenge. `kind` is `manual_txt` (add the record), `manual_txt_checking` (it was confirmed; DNS and the authority are checking) or `manual_txt_remove` (the order is done; the record can be removed). `order_id` identifies the order. `records` has one entry: `name` is the DNS name without a trailing dot, `value` is the TXT value. `expires_at` is set for `manual_txt` and is one hour after the record was published. `state` is `waiting_owner` only while `kind` is `manual_txt`.
- `propagation` is omitted except for a `dns-01` certificate that has been issued. `checked` means this host saw the TXT record. `assumed` means it did not, Core waited, and the authority validated anyway.
- `handshake_errors` counts failed TLS handshakes since this process started. A change of this number alone does not send `tls.changed`.

Errors:

- `503` TLS is not available in this Core

Events: none.

### GET /v1/update

Auth: any key
Effect: Reports the desktop app's updater, as that app last described it. A Core with no desktop report in the last 15 seconds answers with every flag false. The response sends `Cache-Control: no-store`.

Request: no body.

Response: `200`

```json
{
  "supported": true,
  "version": "1.2.3",
  "available_version": "1.2.4",
  "ready": true,
  "downloading": false,
  "automatic": true,
  "error": false
}
```

- `supported` is true when this desktop can update itself.
- `version` is the desktop version that is running. An empty string means no fresh report.
- `available_version` is the version already downloaded and ready to install. Omitted when there is none.
- `ready` is true when that package can be installed. `downloading` is true while the desktop is still downloading it.
- `received_bytes` and `total_bytes` are how much of the package has arrived and its size, while `downloading` is true and the size is known; omitted otherwise. They are as fresh as the desktop's last report (about every two seconds).
- `automatic` is true when the desktop will install a ready update by itself.
- `phase` is omitted while idle. `requested` means an install has been asked for. `waiting_terminal` means a program runs in a desktop terminal tab and the restart would end it; the desktop waits before asking Core to prepare. `waiting_steps` means a run or a memory review is still finishing. `waiting_persistence` means a run cannot be saved for a restart. `waiting_idle` means runs are going and will not be suspended. `restarting` means the desktop is restarting. Until the desktop has accepted an install request, `phase` stays `requested` even if the desktop has already moved on.
- `busy_terminals` (array of strings) names the desktop terminal tabs the restart waits on, each by its program or else its title, while `phase` is `waiting_terminal`; omitted otherwise.
- `error` is true when the last download or restart failed. There is no error message. While an install request is still waiting for the desktop, `error` is false.
- A report older than 15 seconds is discarded. The body is then `supported`, `ready`, `downloading`, `automatic` and `error` all false, and `version` `""`, with `available_version`, `received_bytes`, `total_bytes` and `phase` omitted.

Errors: none.

Events: none.

### GET /v1/update/standalone

Auth: admin
Effect: Reports this standalone Core's own updater. A desktop-bundled Core and a development build do not have one. The response sends `Cache-Control: no-store`.

Request: no body.

Response: `200`

```json
{
  "version": "1.2.3",
  "auto": true,
  "latest": "1.2.4",
  "last_check": "2026-10-14T03:00:00Z"
}
```

- `version` is the version of this Core.
- `auto` is true when a newer release found by the periodic check is installed by itself. It is read from the current settings on every call. `POST /v1/update/standalone` installs a newer release even when `auto` is false.
- `phase` is omitted while idle. `checking` is a check in progress. Then `downloading`, `waiting` (until a safe point to restart), `installing` and `restarting`.
- `latest` is the newest release the last check found. Omitted when that check found nothing newer.
- `last_check` is when a check last finished. Omitted until the first check finishes.
- `last_error` is the last check or install failure. Omitted when the last check succeeded. It can name a rate limit.
- `rate_limited_until` is when an anonymous rate limit resets. Omitted when no limit applies. It is read live, not frozen at `last_check`.

Errors:

- `404` not a standalone Core

Events: none.

### GET /v1/usage

Auth: any key
Effect: Returns recorded model-request attempts, newest first, plus totals for the same filter. Records do not contain prompts, replies or credentials. Deleting a conversation deletes its records. Editing or compacting a conversation does not.

Query: all optional.

- `session` matches that conversation, including every lane of it, or one lane when the value is the conversation id, a tilde, and the lane id.
- `model`, `provider`, `purpose`, `source` and `status` keep rows whose field is exactly that string.
- `from` and `to` are RFC3339. `from` is inclusive and `to` is exclusive (`started` >= `from` and `started` < `to`). When both are set, `to` must be after `from`. A date with no time is rejected.
- `origin` is `interactive`, `scheduled`, `compaction`, `memory_review` or `recap`. Omitted returns every bucket. It narrows the page, the summary, and every breakdown except `breakdown.origins`.
- `executor` is omitted, `gyres`, `all`, `agents`, `codex`, `grok`, `claude`, `pi` or `dsh`. Omitted and `gyres` keep Core's own rows (a missing `executor` counts as `gyres`). `agents` keeps every external-agent row. `all` keeps every row. `codex`, `grok`, `claude` and `pi` keep that agent (`dsh` is accepted and has no per-turn rows). It narrows the page, the summary, and every breakdown except `breakdown.executors`.
- `masked` is `true` (keep only rows where the privacy plugin masked at least one value) or `false`. Omitted means `false`.
- `project` is a Project id. It keeps the rows of that Project's conversations: every conversation bound to the Project's workspace (its chats and their side lanes, scheduled runs in it, Task attempts in it) and every conversation of a Task that belongs to the Project. Requests without a conversation (hooks and plugins outside a chat) are left out. It narrows the page, the summary and every breakdown. An unknown id is `404`.
- `trace_item` is a Project list item id (up to 128 ASCII letters, digits, hyphens or underscores). It keeps rows attributed to that item: rows that recorded the item id directly, and older rows without recorded item attribution whose conversation is bound to or linked with the item (including its spawned subagents in the same Project). It combines with `project` and other filters.
- `root_session` is a conversation id (a lane handle uses its base conversation). It keeps rows belonging to that conversation and its spawned subagent tree, matching rows that recorded the root id directly as well as older rows resolved through saved child lineage. It combines with other filters.
- `tz` is an integer number of minutes, from -840 to 840, the same value JavaScript's `getTimezoneOffset()` returns. It names `breakdown.days` and `breakdown.day_models` and places `breakdown.hours`: that many minutes are subtracted from the UTC time (a negative value moves the clock forward) and the result is formatted `YYYY-MM-DD` (or read as weekday and hour). One offset applies to the whole range; daylight-saving changes inside it are not modelled. Omitted means `0`.
- `offset` is how many matching rows to skip. Omitted means `0`. Past the end, `records` is empty and `total` is still the full count.
- `limit` is the page size. Omitted or `0` means 100. Above 200 is treated as 200. The response `limit` is the value after that rule.

A row's origin bucket is `plugins` when `purpose` is anything other than empty, `chat`, `compaction`, `memory_review` or `recap`. Otherwise `compaction`, `memory_review` and `recap` stay in the bucket of that name. Otherwise `source` `scheduled` is `scheduled`, and everything else is `interactive`. `plugins` is not a legal `origin` query value.

Request: no body.

Response: `200`

```json
{
  "records": [
    {
      "version": 1,
      "id": "0123456789abcdef0123456789abcdef",
      "request_id": "fedcba9876543210fedcba9876543210",
      "attempt": 1,
      "session_id": "2026-10-14T12-00-00_01234567-89ab-cdef-0123-456789abcdef",
      "run_id": "abcdef0123456789abcdef0123456789",
      "source": "interactive",
      "provider": "default",
      "model": "example-model",
      "format": "chat_completions",
      "purpose": "chat",
      "started": "2026-10-14T12:00:00Z",
      "finished": "2026-10-14T12:00:02Z",
      "duration_ms": 2000,
      "status": "completed",
      "usage_state": "reported",
      "usage": {
        "cache_usage_reported": true,
        "input_tokens": 100,
        "output_tokens": 20,
        "cache_read_tokens": 40,
        "cache_write_tokens": 0
      }
    }
  ],
  "summary": {
    "cache_known": 1,
    "cache_input": 140,
    "cache_read": 40,
    "requests": 1,
    "known": 1,
    "partial": 0,
    "unknown": 0,
    "duration_ms": 2000,
    "tokens": { "input": 100, "output": 20, "cache_read": 40, "cache_write": 0 },
    "cost_usd": 0,
    "cost_known": 0,
    "failed": 0,
    "timed_calls": 0,
    "first_token_median_ms": null,
    "first_token_p90_ms": null,
    "speed_tps": null
  },
  "breakdown": {
    "sessions": [
      {
        "session_id": "2026-10-14T12-00-00_01234567-89ab-cdef-0123-456789abcdef",
        "requests": 1,
        "known": 1,
        "partial": 0,
        "unknown": 0,
        "tokens": { "input": 100, "output": 20, "cache_read": 40, "cache_write": 0 },
        "last": "2026-10-14T12:00:00Z",
        "models": ["example-model"],
        "origins": {
          "interactive": {
            "requests": 1,
            "known": 1,
            "partial": 0,
            "unknown": 0,
            "tokens": { "input": 100, "output": 20, "cache_read": 40, "cache_write": 0 }
          }
        },
        "cost_usd": 0,
        "cache_known": 1,
        "cache_input": 140,
        "cache_read": 40,
        "failed": 0
      }
    ],
    "days": [
      {
        "key": "2026-10-14",
        "requests": 1,
        "known": 1,
        "partial": 0,
        "unknown": 0,
        "tokens": { "input": 100, "output": 20, "cache_read": 40, "cache_write": 0 },
        "last": "2026-10-14T12:00:00Z",
        "cost_usd": 0,
        "cache_known": 1,
        "cache_input": 140,
        "cache_read": 40,
        "failed": 0,
        "sessions": 1,
        "top_model": "example-model"
      }
    ],
    "models": [
      {
        "key": "example-model",
        "requests": 1,
        "known": 1,
        "partial": 0,
        "unknown": 0,
        "tokens": { "input": 100, "output": 20, "cache_read": 40, "cache_write": 0 },
        "last": "2026-10-14T12:00:00Z",
        "cost_usd": 0,
        "cache_known": 1,
        "cache_input": 140,
        "cache_read": 40,
        "failed": 0,
        "timed_calls": 0,
        "first_token_median_ms": null,
        "first_token_p90_ms": null,
        "speed_tps": null
      }
    ],
    "origins": [
      {
        "key": "interactive",
        "requests": 1,
        "known": 1,
        "partial": 0,
        "unknown": 0,
        "tokens": { "input": 100, "output": 20, "cache_read": 40, "cache_write": 0 },
        "last": "2026-10-14T12:00:00Z",
        "cost_usd": 0,
        "cache_known": 1,
        "cache_input": 140,
        "cache_read": 40,
        "failed": 0
      },
      {
        "key": "scheduled",
        "requests": 0,
        "known": 0,
        "partial": 0,
        "unknown": 0,
        "tokens": { "input": 0, "output": 0, "cache_read": 0, "cache_write": 0 },
        "cost_usd": 0,
        "cache_known": 0,
        "cache_input": 0,
        "cache_read": 0,
        "failed": 0
      },
      {
        "key": "compaction",
        "requests": 0,
        "known": 0,
        "partial": 0,
        "unknown": 0,
        "tokens": { "input": 0, "output": 0, "cache_read": 0, "cache_write": 0 },
        "cost_usd": 0,
        "cache_known": 0,
        "cache_input": 0,
        "cache_read": 0,
        "failed": 0
      },
      {
        "key": "memory_review",
        "requests": 0,
        "known": 0,
        "partial": 0,
        "unknown": 0,
        "tokens": { "input": 0, "output": 0, "cache_read": 0, "cache_write": 0 },
        "cost_usd": 0,
        "cache_known": 0,
        "cache_input": 0,
        "cache_read": 0,
        "failed": 0
      },
      {
        "key": "recap",
        "requests": 0,
        "known": 0,
        "partial": 0,
        "unknown": 0,
        "tokens": { "input": 0, "output": 0, "cache_read": 0, "cache_write": 0 },
        "cost_usd": 0,
        "cache_known": 0,
        "cache_input": 0,
        "cache_read": 0,
        "failed": 0
      },
      {
        "key": "plugins",
        "requests": 0,
        "known": 0,
        "partial": 0,
        "unknown": 0,
        "tokens": { "input": 0, "output": 0, "cache_read": 0, "cache_write": 0 },
        "cost_usd": 0,
        "cache_known": 0,
        "cache_input": 0,
        "cache_read": 0,
        "failed": 0
      }
    ],
    "executors": [
      {
        "key": "gyres",
        "requests": 1,
        "known": 1,
        "partial": 0,
        "unknown": 0,
        "tokens": { "input": 100, "output": 20, "cache_read": 40, "cache_write": 0 },
        "last": "2026-10-14T12:00:00Z",
        "cost_usd": 0,
        "cache_known": 1,
        "cache_input": 140,
        "cache_read": 40,
        "failed": 0
      }
    ],
    "day_models": [
      {
        "day": "2026-10-14",
        "key": "example-model",
        "requests": 1,
        "tokens": { "input": 100, "output": 20, "cache_read": 40, "cache_write": 0 }
      }
    ],
    "hours": [
      { "weekday": 3, "hour": 12, "requests": 1, "total_tokens": 160 }
    ]
  },
  "total": 1,
  "offset": 0,
  "limit": 100
}
```

- `records` is the page, newest `started` first. The same `started` is ordered by `id` descending. The array is empty, not null, when nothing matches. `total` counts every matching row, not just the page. `summary` and `breakdown` also cover every matching row.
- `version` is `1`. `id` is 32 lowercase hex and identifies one attempt. `request_id` is the logical request; retries share it and get a new `id` and a higher `attempt`. `session_id` is the conversation. `lane` is omitted for the main lane; otherwise `session_id` is the base conversation and the lane handle is `session_id`, a tilde, and `lane`. `run_id` is the run. `schedule_id` is set when a scheduled task started the run.
- `project_id`, `root_session_id` and `trace_item_id` are optional attribution snapshots captured when the request was recorded: the Project id when bound to one, the base conversation id at the root of the session tree, and the bound or inherited Project list item id. Omitted when empty and on older rows.
- `source` is the label the turn was started with, such as `interactive`, `scheduled` or `background`. `provider` and `model` are what the request was sent to. `fallback_from` is `provider id/model` of the conversation's model when a fallback model served this request instead, and is omitted otherwise.
- `format` is `chat_completions` or `responses` for Core's own request. For an external-agent row it is the agent name, `codex`, `grok`, `claude` or `pi`.
- `purpose` is why the request was made: `chat`, `compaction`, `memory_review`, `recap`, or a hook or plugin purpose. Older rows may omit it; that means chat.
- `caller` is omitted for Core's own requests. It is `hook:` plus a handler id, or `key:` plus an access key id, when the request was made for that caller.
- `started` is when the attempt began; once a Core attempt finishes, it is when the request was sent to the provider. `finished` is omitted until it ends; for a Core attempt it is when the stream ended. `duration_ms` is the model call, not tool time, and is `0` until the attempt finishes. These match the `usage` event's `started_at` and `finished_at`.
- `step` is the model call's step within its run, counting from 1; retries and fallbacks of one step share it and `request_id`. It is omitted for requests outside a run's steps (Memory reviews, recaps, hook requests) and on older rows. An assistant message stores the same `request_id` and `step`, so a reply joins to its rows.
- `first_token_at` is when the stream delivered its first text, reasoning, tool name or tool-input fragment. It is omitted when nothing streamed (a failure before output, a reply delivered whole) and on older rows.
- `api_duration_ms` is set on a Claude row when Claude reported the time the turn spent in model requests, tools excluded. It is omitted otherwise.
- `status` is `running` while the attempt is open, then `completed`, `failed` or `cancelled`. An attempt still `running` when Core restarts is returned as `interrupted`.
- `usage_state` is `reported` when a successful attempt included usage, `partial` when a failed or cancelled attempt included some, and `unknown` when none arrived. Do not read zeros as a bill when `usage_state` is `unknown`. A restarted `running` attempt is returned as `unknown`. An external-agent row is `reported` when its `status` is `completed` and `partial` otherwise.
- `usage.input_tokens` is non-cached input. `output_tokens` includes reasoning tokens when the provider includes them there. `cache_read_tokens` and `cache_write_tokens` are separate. `cache_usage_reported` is true when the provider reported cache figures, and is omitted when false.
- `executor` is omitted for Core (read those rows as `gyres`) and is `codex`, `grok`, `claude` or `pi` for an external agent. `cost_usd` is that agent's own estimate for the turn, and `cost_source` is `agent_estimate`. Both are omitted when the agent gave no estimate. Core does not price its own requests.
- `error` on a failed Core attempt is `模型请求失败；详情见所属对话`. On a cancelled Core attempt it is `请求已取消`. `failure`, when present, is the same shape as a request error's `failure` (`code`, `message`, `http_status`, `details`) and is a sanitised provider error. A cancelled attempt omits `failure`.
- `masked` is how many values the privacy plugin replaced with placeholders in a Core request, and `masked_kinds` their kinds, sorted and distinct. Both are omitted when nothing was masked. Values are never recorded.
- `diagnostics`, when present, compares this attempt with the previous one for the same conversation and purpose. It holds hashes only, never the prompt. `kind` is `baseline`, `unchanged`, `append_only`, `changed` or `limited`. `changes` lists what moved: `route`, `context`, `system`, `tools`, `parameters`, `history`. `previous_attempt` is the earlier attempt id. `first_difference` names the first item that differs. `common_items`, `item_count` and `previous_items` count items. `request_bytes` is the payload size. `body_hash`, `system_hash`, `tools_hash` and `parameters_hash` are hex digests. `context_epoch` names the context snapshot. `limited` is true when the comparison stopped at 4096 items.
- `summary.requests`, `known`, `partial` and `unknown` count rows by `usage_state` (`known` is `reported`; anything other than `reported` or `partial` counts as `unknown`). `tokens` sums every matching row: `input`, `output`, `cache_read`, `cache_write`. `duration_ms` sums the attempts. `cache_known` counts rows that are `reported` and have `cache_usage_reported`. For those rows only, `cache_input` is input plus cache read plus cache write, and `cache_read` is the cache-read sum. `cost_usd` sums agent estimates, and `cost_known` counts the rows that had one.
- `breakdown.sessions` is one object per conversation, largest token total first, then latest `last`, then `session_id`. `models` on a session is the distinct model names, sorted. `origins` on a session has only the buckets that had rows. `cost_usd` sums that session's agent estimates.
- `breakdown.days` is sorted by `key` ascending. `key` is the `YYYY-MM-DD` from `tz`. `breakdown.models` is one object per model name (`key`), largest token total first.
- `breakdown.origins` always has six objects, in this order, even when every count is zero and even when `origin` filtered the rest of the response: `interactive`, `scheduled`, `compaction`, `memory_review`, `recap`, `plugins`. A group has `key`, `requests`, `known`, `partial`, `unknown`, `tokens`, `cost_usd`, and `last` (omitted when the group is empty).
- `summary.failed` counts rows with `status` `failed`. `summary.timed_calls` counts Core's own timed calls: a call with `first_token_at`, a `finished` after it, and `reported` usage with output tokens (the rule of `GET /v1/sessions/{id}/usage`); external-agent rows are never timed. `speed_tps` is Σ output tokens of timed calls ÷ Σ (`finished` − `first_token_at`) in seconds, to one decimal. `first_token_median_ms` is the median of (`first_token_at` − `started`) over timed calls (the mean of the two middle values for an even count); `first_token_p90_ms` is the nearest-rank 90th percentile. The three are `null` when `timed_calls` is 0, never 0.
- Every group in `sessions`, `days`, `models`, `origins` and `executors` has `cache_known`, `cache_input` and `cache_read` with the summary's rule (hit rate is `cache_read` ÷ `cache_input` over `cache_known` rows), and `failed`. Only `models` rows add `timed_calls`, `first_token_median_ms`, `first_token_p90_ms` and `speed_tps`, with the summary's rule. Only `days` rows add `sessions` (distinct conversations that day) and `top_model` (the `models` key with the largest token total that day, ties by key; `""` when none).
- `breakdown.executors` is one group per executor (`key` is `gyres` for Core's own rows, else the agent name), largest token total first, then `key`. It ignores `executor` and honours every other filter, `origin` included.
- `breakdown.day_models` is one object per day and model with rows: `day` as in `days`, `key` as in `models`, `requests` and `tokens`. Sorted by `day`, then largest token total, then `key`.
- `breakdown.hours` is one cell per weekday and hour with rows, in local time from `tz`: `weekday` 0–6 (0 is Sunday, as JavaScript's `getDay()`), `hour` 0–23, `requests`, and `total_tokens` (input + output + cache read + cache write). Sorted by `weekday`, then `hour`. Empty cells are omitted.
- Older Cores omit every field in the three items above; clients treat them as optional.
- `days`, `models`, `sessions`, `executors`, `day_models` and `hours` are empty arrays when they have no rows. They are not null.

Errors:

- `400` invalid time filter
- `400` invalid pagination (`offset` or `limit` is not a whole number, or is negative)
- `400` invalid time range (`to` is not after `from`)
- `400` invalid origin
- `400` invalid executor
- `400` invalid time zone
- `400` invalid masked filter
- `400` invalid trace_item
- `400` invalid root_session
- `404` project not found
- `500` cannot read usage records

Events: none.

### POST /v1/privacy/preview

Auth: any key
Effect: Masks a text the way the privacy plugin's current settings would mask a model request, and lists what it replaced. Nothing is remembered, logged or written: the placeholders are not kept for restoring replies.

Request:

```json
{ "text": "my key is sk-..." }
```

`text` is required, at most 256 KiB as UTF-8. An empty string answers an empty result.

Response: `200`

```json
{
  "masked": "my key is {{API_KEY_k3v9x2mq}}",
  "hits": [{ "placeholder": "{{API_KEY_k3v9x2mq}}", "kind": "API_KEY", "head": "sk-a", "len": 51 }]
}
```

- `hits` has one entry per replacement, in text order; an empty array when nothing matched. `head` is the value's first two to four characters (never more than half), `len` its length in characters.

Errors:

- `400` invalid JSON body, or `text` missing
- `404` `{"code": "plugin_disabled"}` when the privacy plugin is off
- `413` text is larger than 256 KiB
- `500` the privacy plugin is on but its manifest does not load

Events: none.

### POST /v1/privacy/rules/check

Auth: any key
Effect: Checks custom masking rules the way Core reads them and returns them tidied, so the rules editor on the privacy plugin's card can refuse a bad rule before it saves `custom_rules`. Nothing is stored.

Request:

```json
{ "rules": [{ "kind": "api key", "prefix": "oc_sk_" }, { "kind": "ORDER", "regex": "order=(\\d{6,})" }] }
```

Each rule has a `kind` and either `prefix` or `regex`.

Response: `200`

```json
{ "rules": [{ "kind": "API_KEY", "prefix": "oc_sk_" }, { "kind": "ORDER", "regex": "order=(\\d{6,})" }] }
```

- Kinds are normalised to placeholder form (`redact.RuleKind`: upper case, `_`, starting with a letter, at most 24; empty is `CUSTOM`); rules with neither prefix nor regex and exact repeats are dropped.

Errors:

- `400` invalid JSON body; or `{"error": "..."}` naming the rule that cannot be used: both prefix and regex, a prefix outside 3 to 64 characters, a regex over 300 characters or that does not compile (RE2) or matches empty text, more than 32 rules, a `;` or line break in a prefix or regex (the setting stores rules on one line), or rules that together would not fit the setting's 8 KiB

Events: none.

### GET /v1/version

Auth: any key
Effect: Reports this Core's build version and the interface version. The response sends `Cache-Control: no-store`.

Request: no body.

Response: `200`

```json
{ "version": "dev", "api_version": 1 }
```

- `version` is the Core build version. A development build sends `dev`. A release build sends its version string.
- `api_version` is an integer. It goes up by one on every breaking change listed in CHANGELOG.md. Additions do not change it. A frontend compares it with the `api_version` it was built for. A Core that answers this route with `404` is older than this spec.

Errors: none.

Events: none.

### POST /v1/browser-runtime/install

Auth: any key
Effect: Starts installing the managed browser, if it is not already installed or already installing. The call returns as soon as the job is accepted. Poll `GET /v1/browser-runtime` for progress. A second call while an install is running, or while the browser is already ready, does not start another install.

Request: no body.

Response: `202`

The body is the same object as `GET /v1/browser-runtime`. When a new install starts, `state` is `installing` and `phase` is `checking` until the job moves on. The install gives up after 15 minutes.

Errors:

- `503` the managed browser is not running in this Core. The body is only `{"error":"Browser unavailable"}`, with no `failure`.
- `400` the install could not start. The body is only `{"error":"<reason>"}`, with no `failure`. When this host cannot install it and the browser is not already present, the reason is `automatic installation supports macOS Apple silicon, Linux amd64/arm64, and Windows amd64/arm64`. A later GET then has `state` `error` and the same text in `error`.

Events: none.

### POST /v1/code-runtime/install

Auth: any key
Effect: Starts installing the managed code runtime, if it is not already installed or already installing. The call returns as soon as the job is accepted. Poll `GET /v1/code-runtime`. A second call while an install is running, or while a ready runtime file is present, does not start another install.

Request: no body.

Response: `200`

The body is the same object as `GET /v1/code-runtime`. When a new install starts, `state` is `installing`. The install gives up after 15 minutes.

Errors:

- `503` the code runtime is not running in this Core. The body is only `{"error":"code runtime unavailable"}`, with no `failure`.
- `503` the install could not start. The body is only `{"error":"<reason>"}`, with no `failure`. On a host the runtime does not support (see `GET /v1/code-runtime`) the reason names the platform. A later GET then has `state` `error` and the same text in `error`.

Events: none.

### POST /v1/identity/challenge

Auth: none
Effect: Proves that this Core holds a given access key, without the client sending that key. A client runs it before it sends its key to an address it is not sure about: an address found on the local network (the `_gyres._tcp` TXT `id` is public, so anything can claim it), or a saved address that may now belong to another device. Changes nothing. Nothing about the request is logged. The response sends `Cache-Control: no-store`.

Request:

```json
{
  "key_id": "0123456789abcdef01234567",
  "nonce": "000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f",
  "target": "http://192.0.2.10:15100"
}
```

- `key_id` (string, required, 1–64 characters) names the client's key without revealing it. For a key of the form `gyres_<id>_<secret>` it is `<id>`. For any other key it is `legacy-` followed by the first 24 lowercase hex characters of the SHA-256 of the whole key. Another Core holding a peer key `gyp_<id>_<secret>` (see [Bot peers](peers.md)) names it `peer-<id>`; the proof is computed the same way from that key.
- `nonce` (string, required) is 32 to 128 lowercase hex characters, an even number, fresh random for every challenge (send at least 16 random bytes; 32 is recommended).
- `target` (string, required, at most 512 bytes, no control characters) is the `http` or `https` origin the client sent this request to: scheme, host and optional port, no path other than `/`, no query, fragment or user info.
- The body is one JSON object of at most 4096 bytes with only these fields.

Response: `200`

```json
{
  "instance_id": "0123456789abcdef0123456789abcdef",
  "target_ok": true,
  "proof": "d9600a2ec1215ce953bcdd7ef1ea0893fde6ce3012a0f22c1acfa0dd97c9c761"
}
```

- `instance_id` is the same value as in `GET /v1/identity`.
- `target_ok` is true when `target` is one of the origins `GET /v1/identity` lists in `addresses` at this moment. Scheme and host compare without case and a missing port counts as 80 or 443. Forwarding headers are not used.
- `proof` is 64 lowercase hex characters: `HMAC-SHA256(k, m)`, where `k` is the 32-byte SHA-256 of the full access key (UTF-8) and `m` is the UTF-8 text `gyres-identity-v1`, `nonce`, `instance_id`, `target` (exactly as sent) and `1` or `0` for `target_ok`, joined with `\n` (one newline byte, none at the end).
- To verify, compute the same HMAC from your stored key, the nonce you sent, the target you sent and the `instance_id` and `target_ok` received, compare in constant time, and check `instance_id` against the one you saved for this Core. Send the key only when it matches. A relay that forwards your challenge to the real Core gets `target_ok` false, since your target names the relay, and cannot change the flag without breaking the proof. Accept `target_ok` false only for an address you already trust for other reasons (one you saved, for example behind a proxy or a port forward), never for a newly discovered one.
- An unknown or malformed `key_id` answers the same way, with a proof that does not verify under any key, so the route does not reveal which key ids exist. A revoked or replaced key still gets a valid proof; sending it then returns `401`.
- Test vectors: [identity-proof-vectors.json](../identity-proof-vectors.json).

Errors:

- `400` invalid request (body is not one JSON object of the fields above, a field is missing or malformed, or the body is larger than 4096 bytes)
- `429` too many attempts; try again later. More than 60 challenges from one client address within one minute; the address is taken under the same trusted-proxy rules as pairing. The response sets `Retry-After: 60`.
- `404` identity proof is not available (Core runs without access keys). A Core older than this route answers `401`, because it needs a key for every unknown route.

Events: none.

### POST /v1/tls/issue

Auth: admin
Effect: Asks Core to obtain or renew the ACME certificate in the background. Saving HTTPS settings does not start an order; this call does. The first certificate, and a certificate from a newly chosen authority, come only from this call. The response sends `Cache-Control: no-store`.

Request:

```json
{ "force": false }
```

- `force` (boolean, optional) renews even when the current certificate is not due yet. Omitted means false. An empty body is accepted and means false. Unknown fields are ignored. The body is at most 65536 bytes.

Response: `202`

The body is the same object as `GET /v1/tls`, read just after the order was accepted. With no certificate yet, `state` is `issuing`. A renewal of a certificate that is already being served can stay `active` until the order moves it. A refused call does not send `tls.changed`. An accepted call sends it when the status changed, and the order sends it again whenever the status changes after that. `handshake_errors` alone does not. Read `GET /v1/tls` again after the event.

Errors:

- `503` TLS is not available in this Core
- `400` invalid json (a body was sent and it is not JSON, or it is larger than 65536 bytes)
- `409` the order was not started. The body has `error` and `code`, and no `failure`:

```json
{ "error": "the certificate is not due for renewal", "code": "not_due" }
```

- `code` `not_acme`, error `TLS is not enabled with an ACME certificate`: HTTPS is off, the source is not ACME, or the saved settings do not validate.
- `code` `busy`, error `an order is already running`.
- `code` `rate_limited`, error `the certificate authority's rate limit applies until retry_at`. `GET /v1/tls` carries that time on `last_error.retry_at`.
- `code` `not_due`, error `the certificate is not due for renewal`: a current certificate from the configured authority is not yet inside its renewal window, and `force` is false.

Events: `tls.changed`

### POST /v1/update

Auth: admin
Effect: Asks the desktop app to install the update it has already downloaded and marked ready. This call does not download a package. A repeat while that request is still in progress, or while the desktop is already restarting or waiting, is accepted again and does not replace the first request. The response sends `Cache-Control: no-store`.

Request:

```json
{ "version": "1.2.4" }
```

- `version` (string) must be exactly the `available_version` from a fresh `GET /v1/update`. The body is one JSON object of at most 128 KiB and may contain only the fields listed here.
- `force` (boolean, optional) restarts without waiting for programs in desktop terminal tabs (`phase` `waiting_terminal`). Unlike a plain repeat, it replaces a pending request.
- `cancel` (boolean, optional) withdraws a pending install request instead; `version` is then not needed. With automatic installation on, the desktop then leaves this version until its next launch or an explicit request.

Response: `202`

```json
{ "accepted": true }
```

Until the desktop accepts the request, `GET /v1/update` reports `phase` `requested` and `error` false.

Errors:

- `400` invalid settings request (the body is not a JSON object of the field above, or is larger than 128 KiB)
- `409` update is not ready; refresh status. The desktop has not reported in the last 15 seconds, `supported` or `ready` is false, or `version` is empty or is not the reported `available_version`.
- `409` no restart to cancel; refresh status. For `cancel`: the desktop has not reported in the last 15 seconds, is not supported, or is already restarting.

Events: none.

### POST /v1/update/standalone

Auth: admin
Effect: Checks now for a newer standalone release and, when one is found, installs it and restarts Core. This runs even when `auto` is false. The call waits for the check, up to 2 minutes. When an install is already past the checking step, the call does not start another check and reports that install. The response sends `Cache-Control: no-store`.

Request: no body.

Response: `200`

```json
{ "latest": "1.2.4", "installing": true }
```

- `latest` is the release the check found. An empty string means this Core is already current.
- `installing` is true when a newer release was found and installation follows, or when an install was already running. It is false when `latest` is empty.

Errors:

- `404` not a standalone Core
- `429` the anonymous rate limit has not reset. The message says when a check is allowed again. There is no `Retry-After` header. `GET /v1/update/standalone` reports the same deadline as `rate_limited_until`.
- `502` the check failed, or it did not finish within 2 minutes

Events: none.

### PUT /v1/task-limits

Auth: any key
Effect: Replaces the global task-round cap. Both fields are required. Tasks that are already running keep the cap they started with; the new values apply to tasks that start afterwards.

Request:

```json
{ "enabled": true, "max_turns": 150 }
```

- `enabled` (boolean) turns the cap on or off. Turning it off keeps `max_turns`.
- `max_turns` (integer) is the cap, from 100 through 4294967295. A fraction, a negative number, or a number above that range is rejected.
- `goal_max_continuations` (integer, optional) is the goal continuation cap, 1 through 10000. Left out, the saved value stays.
- `revision` (string, optional) is the value from `GET /v1/task-limits` or the previous save's response. When sent and the saved values have changed since, nothing is saved (`409`). Left out, the save is unconditional.
- The body is at most 4096 bytes. Unknown fields are ignored. Omitting either field is rejected.

Response: `200`

The body is the saved object, the same shape as `GET /v1/task-limits`, with the new `revision`.

Errors:

- `400` `enabled 和 max_turns 必须完整提供，次数必须是至少 100 的整数` — the body is not JSON, is larger than 4096 bytes, a field is missing, or `max_turns` is not a whole number in range
- `400` `最大循环次数必须是至少 100 的整数` — both fields were read and `max_turns` is below 100
- `409` `配置已在其他窗口更新，请重新加载后再修改` — `revision` is not the current one
- `500` the setting could not be saved

Events: none.

### POST /v1/diagnostics/client-error

Auth: any key
Effect: Records a sanitized client-side error event into Core's rotated client error log (`<home>/logs/client.jsonl`). Every string field is scrubbed for secrets before writing, and query parameters or URL fragments are stripped from `route`. The response sends `Cache-Control: no-store`.

Request:

```json
{
  "kind": "react_boundary",
  "client": "web",
  "message": "Cannot read properties of undefined",
  "stack": "TypeError: ...",
  "component_stack": "at SettingsPage ...",
  "route": "/settings/about",
  "app_version": "0.70.0"
}
```

- `kind` (string, required): one of `error`, `unhandledrejection`, `react_boundary`, `sse_error`.
- `client` (string, required): one of `web`, `desktop`, `mac`, `ios`, `android`.
- `message` (string, required): non-empty error summary (truncated to 2048 bytes).
- `stack` (string, optional): stack trace (truncated to 8192 bytes).
- `component_stack` (string, optional): UI component stack trace (truncated to 4096 bytes).
- `route` (string, optional): client pathname only; query strings and fragments are removed (truncated to 512 bytes).
- `app_version` (string, optional): client build or release version (truncated to 128 bytes).
- The request body is limited to 16 KiB. Requests are rate-limited per access key (30 per minute).

Response: `204` with no body.

Errors:

- `400` invalid JSON, missing `message`, or unsupported `kind` or `client`
- `413` request body exceeds 16 KiB
- `429` too many client error reports (`Retry-After: 5`)
- `500` the error record could not be written

Events: none.

### GET /v1/diagnostics/bundle

Auth: admin
Effect: Builds and returns a redacted `.zip` diagnostics archive (`gyres-diagnostics-YYYYMMDD-HHMMSS.zip`) containing system metadata and bounded, secret-redacted tails of Core's local logs. No secrets, access keys, API keys, TLS private keys, chat transcripts, or workspace files are included. The response sends `Cache-Control: no-store`, `Content-Type: application/zip`, and `Content-Disposition: attachment; filename="gyres-diagnostics-YYYYMMDD-HHMMSS.zip"`.

Request: no body.

Response: `200`

A zip archive containing:

- `metadata.json`: JSON object with `generated_at`, `core_version`, `api_version`, `go_version`, `os`, `arch`, `uptime_seconds`, `mode` (omitted when unset), `enabled_plugins` (sorted plugin names), and `included_logs` (archive paths of included log files).
- `logs/<name>`: bounded tails (up to 2 MiB per file, 16 MiB total) of present allowlisted log files (`core.jsonl`, `client.jsonl`, `core.log`, `app.log`, `updates.log`, and their numeric rotated backups), each scrubbed for secrets before archiving.

Errors:

- `403` administrator key required
- `500` the archive could not be built

Events: none.

### GET /v1/onboarding/probe

Auth: first user
Effect: Performs a read-only, bounded-timeout probe of this Core host's first-run readiness: whether any model, provider, Project, or primary Bot is already configured, which supported local CLI agents are installed or signed in, and whether a local Ollama daemon is reachable. Never writes settings or starts an agent session. Sends `Cache-Control: no-store`.

Request: no body.

Response: `200`

```json
{
  "has_models": false,
  "has_providers": false,
  "has_projects": false,
  "bot_configured": false,
  "agents": [
    {
      "id": "claude",
      "label": "Claude",
      "installed": true,
      "enabled": false,
      "signed_in": true,
      "auth_summary": "Max",
      "version": "2.1.0"
    }
  ],
  "ollama": {
    "reachable": true,
    "base_url": "http://127.0.0.1:11434/v1",
    "models": ["qwen3:32b"]
  }
}
```

- `has_models` is `true` when at least one active provider model, plugin model, or usable enabled external agent is already available.
- `has_providers` is `true` when at least one API provider has been configured or enabled.
- `has_projects` is `true` when at least one Project exists on this Core.
- `bot_configured` is `true` when the primary Bot has been named and configured.
- `agents` lists the supported external CLI agents (`claude`, `codex`, `cursor`, `grok`, `pi`, `dsh`). `signed_in` is `true`, `false`, or `null` when no full check has run yet. `auth_summary` and `version` are omitted when empty.
- `ollama` probes the local Ollama tags endpoint with a short timeout. `reachable` is `false` and `models` is `[]` when Ollama is not running or does not answer in time.

Errors:

- `403` caller is not the first user of this Core

Events: none.
