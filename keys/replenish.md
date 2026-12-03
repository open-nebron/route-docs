# Replenish One-Time PreKeys (`POST /keys/replenish`)

Appends fresh one-time prekeys to the authenticated device's existing pool in `user_keys` when the client detects its pool has fallen below threshold (e.g., `< 20`).

---

## Route Overview

- **Method / Path**: `POST /keys/replenish` (`core-api:4002`, Web Proxy `/api/core/keys/replenish`)
- **Authentication**: Bearer JWT required
- **Rate Limit**: `60` requests / minute per user (`ratelimit:keys_replenish`)
- **Body Limit**: `256 KB`

---

## Request Body

Accepts `{ deviceId, oneTimePreKeys }` (or the full `/keys/publish` payload shape; only new `oneTimePreKeys` are appended without overwriting existing pool keys).

```json
{
  "deviceId": "web-8f1c2d",
  "oneTimePreKeys": [
    { "id": 101, "publicKey": "<base64>" },
    { "id": 102, "publicKey": "<base64>" }
  ]
}
```

---

## Responses

- `204 No Content`: New prekeys appended cleanly (duplicate IDs are skipped without overwriting existing keys).
- `404 Not Found` (`key_bundle_not_found`): Device has not published an initial key bundle yet.
- `400 Bad Request` (`validation_error`): Missing/empty `oneTimePreKeys` or invalid fields.
- `401 Unauthorized` (`invalid_token`): Missing or invalid JWT.
