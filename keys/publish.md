# Publish Identity & PreKey Bundle (`POST /keys/publish`)

Publishes or updates a device's Signal / PQXDH public key bundle for end-to-end encrypted messaging.

---

## Route Overview

- **Method / Path**: `POST /keys/publish` (`core-api:4002`, Web Proxy `/api/core/keys/publish`)
- **Authentication**: Bearer JWT required
- **Rate Limit**: `30` requests / minute per user (`ratelimit:keys_publish`)
- **Body Limit**: `256 KB` (supports Kyber1024 public keys + up to 100 one-time prekeys)

---

## Request Body

```json
{
  "deviceId": "web-8f1c2d",
  "identityPublicKey": "<base64>",
  "signedPreKey": {
    "id": 1,
    "publicKey": "<base64>",
    "signature": "<base64>"
  },
  "oneTimePreKeys": [
    { "id": 1, "publicKey": "<base64>" }
  ],
  "kyberPreKey": {
    "id": 1,
    "publicKey": "<base64>",
    "signature": "<base64>"
  },
  "registrationId": 12345
}
```

### Validation
- `oneTimePreKeys`: array of `1..100` unique prekey entries.
- Upserts idempotently by `(userId, deviceId)` in the `user_keys` MongoDB collection.

---

## Responses

- `204 No Content`: Key bundle stored/updated.
- `400 Bad Request` (`validation_error`): Missing or malformed key fields.
- `401 Unauthorized` (`invalid_token`): Missing or invalid JWT.
- `429 Too Many Requests` (`rate_limit_exceeded`): Rate limit exceeded.
