# Push notifications

Paired mobile devices can register an Apple Push Notification service (APNs) device token with Core so remote notifications arrive when the app is in the background or closed. Core forwards notifications through the Gyres relay whenever Core has a relay credential (even if the relay tunnel switch itself is off).

Push payloads follow a strict zero-content privacy contract: Core never sends conversation titles, chat text, prompts, file paths, or tool inputs to Apple. Payloads contain only localization keys (`title-loc-key` and `loc-key`), sound, optional badge count, interruption level, `thread-id`, and routing metadata (`core_id`, `session_id`, `kind`, `ref_id`).

JSON responses are `application/json`. Every response from these routes sends `Cache-Control: no-store`.

### PUT /v1/push/devices/{id}

Auth: any key
Effect: Registers or updates a push device for the calling user, bound to the calling access key. Each user can keep at most 16 registered devices; adding another evicts the least recently updated device for that user. Devices whose access key is revoked, or that APNs reports as unregistered, are pruned automatically.

Path: `id` stable per-install device identifier (`1`–`128` characters from `[A-Za-z0-9._:-]`).

Request:

```json
{
  "platform": "ios",
  "token": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "sandbox": false,
  "badge_enabled": true,
  "categories": {
    "approval": true,
    "question": true,
    "run_completed": true,
    "run_failed": true
  }
}
```

- `platform` (string, optional, default `"ios"`): currently only `"ios"` is supported.
- `token` (string, required): 64–200 hexadecimal characters representing the APNs device token.
- `sandbox` (boolean, optional, default `false`): `true` for APNs sandbox builds, `false` for production.
- `badge_enabled` (boolean, optional, default `true`): when `true`, APNs payloads include `aps.badge` with the calling user's attention count on this Core; when `false`, `aps.badge` is omitted so alerts still deliver without changing the app icon badge (useful when one device is paired with multiple Cores).
- `categories` (object, optional): per-category opt-in flags (`approval`, `question`, `run_completed`, `run_failed`). Omitted object or omitted flags default to `true`.

Response: `200`

```json
{
  "device_id": "device-uuid",
  "platform": "ios",
  "sandbox": false,
  "badge_enabled": true,
  "categories": {
    "approval": true,
    "question": true,
    "run_completed": true,
    "run_failed": true
  },
  "updated_at": "2026-12-09T12:00:00Z"
}
```

Errors:

- `400` invalid `device_id`, unsupported `platform`, invalid `token`, or invalid JSON body.
- `403` without a real access key (hook tokens and peer keys are refused), or `device_id` already belongs to another user.

Events: none.

### DELETE /v1/push/devices/{id}

Auth: any key
Effect: Unregisters one of the calling user's push devices.

Path: `id` device identifier previously registered with `PUT /v1/push/devices/{id}`.

Request: no body.

Response: `200`

```json
{ "ok": true }
```

Errors:

- `403` without a user access key (hook tokens and peer keys are refused).
- `404` device not found (or belongs to another user).

Events: none.

### GET /v1/push/status

Auth: any key
Effect: Reports whether Core is ready to send remote push notifications through the relay and how many active push devices the calling user has registered.

Request: no body.

Response: `200`

```json
{
  "relay_push_ready": true,
  "registered": true,
  "device_count": 1
}
```

- `relay_push_ready` (boolean): `true` when Core has a valid Gyres account session or is configured for a self-hosted relay (independent of whether the relay WebSocket tunnel switch is enabled).
- `registered` (boolean): `true` when `device_count > 0`.
- `device_count` (integer): number of active registered push devices belonging to the calling user.

Errors: none.

Events: none.
