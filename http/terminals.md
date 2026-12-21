# Interactive terminals

Core hosts up to five interactive pseudo-terminal (PTY) sessions on the host machine and streams their output over framed HTTP responses. Terminal routes require an administrator access key.

JSON responses are `application/json`. Every response from these routes sends `Cache-Control: no-store`.

## Stream framing

`GET /v1/terminals/{id}/stream` returns an `application/octet-stream` body containing a sequence of binary frames. Each frame uses a 5-byte header followed by a payload:

```text
[1 byte type][4 bytes big-endian uint32 payload length][payload bytes]
```

Frame types:

- `0x01` (`data`): raw terminal output bytes from the PTY.
- `0x02` (`exit`): UTF-8 JSON object `{"code": <integer>}` sent after the shell exits and trailing output has drained; the stream closes cleanly afterward.
- `0x03` (`taken_over`): UTF-8 JSON object `{"reason": "replaced"}` sent to an active stream before closing it when another stream attaches to the same session.
- `0x04` (`ready`): UTF-8 JSON object `{"offset": <uint64>, "cols": <integer>, "rows": <integer>}` sent as the first frame of every stream. `offset` is the monotonic byte offset of the first byte that follows on this stream (the replay chunk, if any, followed by live output).
- `0x05` (`ping`): empty payload (`length = 0`) sent periodically as a keepalive.

Core keeps a 128 KiB rolling output buffer per session and tracks the total number of bytes produced since creation. A client that tracks `offset + bytes_received` can reconnect with `?after=<offset>` to receive only bytes produced since that point. When `after` is omitted, `0`, or outside the retained window, Core replays the entire retained buffer and sets `ready.offset` to the start of that window.

Each session supports a single active stream subscriber. Attaching a new stream replaces the previous one: the previous subscriber receives a `0x03` frame (best-effort) and closes, while the new subscriber receives `0x04`, any buffered `0x01` replay, and `0x02` if the shell has already exited. If a subscriber falls behind and its send queue fills, Core closes that stream so PTY reads never stall.

### GET /v1/terminals

Auth: admin
Effect: Reports whether interactive terminals are supported on the Core host, the maximum number of concurrent tabs, and the current terminal sessions ordered by creation time.

Request: no body.

Response: `200`

```json
{
  "supported": true,
  "max_tabs": 5,
  "terminals": [
    {
      "id": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
      "cwd": "/home/user/project",
      "shell": "/bin/zsh",
      "title": "project",
      "alive": true,
      "exit_code": 0,
      "created_at": 1766000000000,
      "active": true,
      "cols": 80,
      "rows": 24
    }
  ]
}
```

- `supported` (boolean): `true` when the Core host supports interactive PTYs.
- `max_tabs` (integer): maximum number of concurrent terminal tabs (`5` when supported, `0` otherwise).
- `terminals` (array): current sessions, including exited tabs that have not yet been deleted.
  - `id` (string): opaque session identifier.
  - `cwd` (string): resolved initial working directory.
  - `shell` (string): shell executable path launched for the session.
  - `title` (string): short label derived from the working directory (`"~"` for the home directory, otherwise the directory basename or root).
  - `alive` (boolean): `true` while the shell process is running.
  - `exit_code` (integer): process exit code once `alive` is `false`.
  - `created_at` (integer): creation timestamp in Unix milliseconds.
  - `active` (boolean, optional): `true` for the currently selected tab; omitted when `false`.
  - `cols`, `rows` (integer): current terminal dimensions.

Errors:

- `403` caller is not an administrator.

Events: none.

### POST /v1/terminals

Auth: admin
Effect: Starts a new interactive shell session in a PTY and marks it as the active tab.

Request: optional JSON object (an empty body uses defaults).

```json
{
  "cwd": "/home/user/project",
  "cols": 120,
  "rows": 36
}
```

- `cwd` (string, optional): desired initial working directory; falls back to the host user's home directory and then the filesystem root if empty or not an existing directory.
- `cols`, `rows` (integer, optional): initial terminal dimensions. Omitted or `0` defaults to `80` by `24`; positive values are clamped to `[2, 500]`.

Response: `201`

Returns the created session object (same fields as an entry of `terminals` in `GET /v1/terminals`).

Errors:

- `400` malformed JSON, unknown fields, or negative `cols`/`rows`.
- `403` caller is not an administrator.
- `409` maximum number of terminal tabs reached.
- `501` interactive terminals are not supported on this host.

Events: none.

### GET /v1/terminals/{id}/stream

Auth: admin
Effect: Attaches to a terminal session and streams framed output bytes as `application/octet-stream`, replacing any existing stream subscriber for the same session.

Path: `id` terminal session identifier.
Query:

- `after` (uint64, optional): last byte offset already received by the client.

Request: no body.

Response: `200`

Headers:

- `Content-Type: application/octet-stream`
- `Cache-Control: no-store`
- `X-Accel-Buffering: no`

Body: binary frame stream as described in [Stream framing](#stream-framing).

Errors:

- `400` invalid `after` query parameter.
- `403` caller is not an administrator.
- `404` terminal session not found.
- `501` interactive terminals are not supported on this host.

Events: none.

### POST /v1/terminals/{id}/input

Auth: admin
Effect: Writes input bytes to a live terminal session's PTY.

Path: `id` terminal session identifier.

Request: body capped at 256 KiB in either of two encodings:

- `Content-Type: application/octet-stream`: raw input bytes written directly to the PTY.
- `Content-Type: application/json`: JSON object `{"data": "<string>"}` whose UTF-8 bytes are written to the PTY.

Response: `204` with no body.

Errors:

- `400` missing or unsupported `Content-Type`, or malformed JSON.
- `403` caller is not an administrator.
- `404` terminal session not found.
- `409` terminal session has exited or is closed.
- `413` request body exceeds 256 KiB.
- `501` interactive terminals are not supported on this host.

Events: none.

### POST /v1/terminals/{id}/resize

Auth: admin
Effect: Resizes a terminal session's PTY dimensions (clamped to `[2, 500]`).

Path: `id` terminal session identifier.

Request:

```json
{
  "cols": 120,
  "rows": 40
}
```

- `cols`, `rows` (integer, required): positive column and row counts.

Response: `204` with no body.

Errors:

- `400` malformed JSON, unknown fields, or non-positive `cols`/`rows`.
- `403` caller is not an administrator.
- `404` terminal session not found.
- `409` terminal session is closed.
- `501` interactive terminals are not supported on this host.

Events: none.

### POST /v1/terminals/{id}/select

Auth: admin
Effect: Marks the terminal session as the active tab.

Path: `id` terminal session identifier.

Request: no body.

Response: `204` with no body.

Errors:

- `403` caller is not an administrator.
- `404` terminal session not found.
- `501` interactive terminals are not supported on this host.

Events: none.

### DELETE /v1/terminals/{id}

Auth: admin
Effect: Terminates the terminal session's process group, closes any active stream, and removes the tab.

Path: `id` terminal session identifier.

Request: no body.

Response: `204` with no body.

Errors:

- `403` caller is not an administrator.
- `404` terminal session not found.
- `501` interactive terminals are not supported on this host.

Events: none.
