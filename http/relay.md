# Gyres relay

The Gyres relay lets paired devices reach this Core from outside the LAN. Core keeps one outbound WebSocket to the relay; devices open their own socket to it and talk to Core through an end-to-end encrypted tunnel (`Noise_NK_25519_ChaChaPoly_SHA256`, Core's static key pinned from `ck`). The relay sees neither requests nor access keys. Tunnelled requests go through the same authentication as direct ones. The relay is off by default. Using the default relay needs a Gyres account sign-in (only this Core signs in; devices never need an account); configuring a custom self-hosted relay URL can authenticate directly with a relay allowlist and/or a shared token instead.

JSON responses are `application/json`. Every response from these routes sends `Cache-Control: no-store`. An error body is `{"error":"<message>","failure":{...}}` unless stated otherwise.

### GET /v1/relay

Auth: admin
Effect: Reports the relay switch, the signed-in account and the connection.

Request: no body.

Response: `200`

```json
{
  "enabled": true,
  "account": { "email": "owner@example.com" },
  "state": "connected",
  "relay_id": "abcdefghijklmnopqrstuvwxyz",
  "address": "https://relay.gyres.app/c/abcdefghijklmnopqrstuvwxyz",
  "client_key": "base64url X25519 public key",
  "has_token": false
}
```

- `account` is `null` when no account is signed in; it has `error` when the session needs a new sign-in.
- `state` is `off`, `connecting`, `connected` or `error` (then `error` holds the reason). It is `off` whenever the connector is not running, which includes `enabled: true` before it has started (for example early in Core's startup) and when the relay identity could not be loaded.
- `relay_id`, `address` and `client_key` name this Core's relay identity, created on first use.
- `custom_url` (string, omitted when using the default relay) is the active custom relay base URL.
- `has_token` (boolean) reports whether a self-hosted relay token is stored; the secret value is never returned.

Errors: none.

Events: none.

### PUT /v1/relay

Auth: admin
Effect: Turns the relay on or off and/or configures a custom self-hosted relay URL and token. Turning on the default relay needs a signed-in account; when a custom `relay_url` is active without a custom account center (or with a `relay_token`), Core bypasses the account sign-in requirement and authenticates directly with the custom relay. Updating `relay_url` or `relay_token` restarts the relay connection cleanly when enabled.

Request: all fields are optional.

```json
{
  "enabled": true,
  "relay_url": "https://relay.example.com",
  "relay_token": "optional-shared-secret"
}
```

- `enabled` (boolean): turns the relay on or off.
- `relay_url` (string): custom relay base URL (`https://…` or loopback `http://…`); `""` resets to the default relay. Resetting to the default relay while enabled without a signed-in account turns the relay off.
- `relay_token` (string): shared secret sent in the registration `credential` field for a self-hosted relay; `""` clears the stored token. Stored in a private `0600` file in Core's home, never in `config.json`.

Response: `200` with the body of `GET /v1/relay`.

Errors:

- `409` with `{"error":"…","code":"sign_in_required"}` when turning on the default relay without an account.
- `400` invalid request or `relay_url` (for example non-loopback `http://`, unsupported scheme, userinfo, query or fragment).

Events: none.

### POST /v1/relay/account/start

Auth: admin
Effect: Asks the account center to email a sign-in code.

Request:

```json
{ "email": "owner@example.com", "turnstile_token": "optional" }
```

- `turnstile_token` (string, optional): browser verification token forwarded to the account center when supplied.

Response: `204`.

Errors: the account center's 4xx status, message, `code` and `Retry-After` header (when present); `502` with `code` `account_unreachable` when it cannot be reached.

Events: none.

### POST /v1/relay/account/verify

Auth: admin
Effect: Signs this Core in with the emailed code. Core keeps the account session in its home, never in `config.json`.

Request:

```json
{ "email": "owner@example.com", "code": "123456" }
```

Response: `200` with the body of `GET /v1/relay`.

Errors: `401` invalid code; others as for start.

Events: none.

### POST /v1/relay/account/login/start

Auth: admin
Effect: Starts a browser-hosted account sign-in challenge with the account center and holds its device code in memory only (never written to disk), replacing any previous pending sign-in.

Request: no body.

Response: `200`

```json
{
  "verification_url": "https://authenticator.gyres.app/login?code=ABCD-EFGH",
  "user_code": "ABCD-EFGH",
  "expires_at": 1700000600,
  "interval": 2
}
```

- `verification_url` (string): browser sign-in URL for the owner to open.
- `user_code` (string): confirmation code shown alongside the link so the owner can match it on the sign-in page.
- `expires_at` (integer): Unix timestamp in seconds when the pending challenge expires.
- `interval` (integer): recommended polling interval in seconds.

Errors: the account center's 4xx status, message, `code` and `Retry-After` header (when present); `502` with `code` `account_unreachable` when it cannot be reached.

Events: none.

### POST /v1/relay/account/login/poll

Auth: admin
Effect: Polls the account center for completion of the held browser sign-in challenge. Once approved, clears the pending challenge, saves the account session in Core's home (never in `config.json`) and restarts the relay connector if enabled.

Request: no body.

Response:

- `202` while the sign-in has not yet been approved in the browser:

```json
{ "status": "pending" }
```

- `200` with the body of `GET /v1/relay` once approved.

Errors:

- `410` with `{"error":"…","code":"expired"}` or `{"error":"…","code":"consumed"}` when no sign-in is pending, the challenge expired, or it was already completed (clears the pending challenge).
- Other account center 4xx statuses forward its message, `code` and `Retry-After` header (when present); `502` with `code` `account_unreachable` when it cannot be reached.

Events: none.

### DELETE /v1/relay/account

Auth: admin
Effect: Signs out, forgets the session and turns the relay off.

Request: no body.

Response: `200` with the body of `GET /v1/relay`.

Errors: none.

Events: none.

### GET /v1/relay/enroll

Auth: any access key
Effect: Gives the calling device a new relay ticket (replacing its previous one) with the relay address and Core's Noise key, so a device paired before the relay was on can use it.

Request: no body.

Response: `200`

```json
{
  "relay": "https://relay.gyres.app/c/abcdefghijklmnopqrstuvwxyz",
  "ck": "base64url X25519 public key",
  "ticket": "base64url 32 bytes"
}
```

Errors:

- `409` with `{"error":"…","code":"relay_off"}` while the relay is off.
- `403` without an access key (hook tokens and peer keys are refused).

Events: none.
