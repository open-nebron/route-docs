# Consume One-Time PreKey (`POST /keys/:userId/:deviceId/prekey-consumed`)

Atomically claims and removes a used X25519 one-time prekey from a peer device's pool after a sender initializes an X3DH/PQXDH session.

---

## Route Overview

- **Method / Path**: `POST /keys/:userId/:deviceId/prekey-consumed` (`core-api:4002`, Web Proxy `/api/core/keys/:userId/:deviceId/prekey-consumed`)
- **Authentication**: Bearer JWT required
- **Rate Limit**: `120` requests / minute per user (`ratelimit:keys_consume`)

---

## Request Body

```json
{
  "preKeyId": 1
}
```

---

## Atomicity & Race Safety

Uses MongoDB `findOneAndUpdate` matching `{ userId, deviceId, "oneTimePreKeys.id": preKeyId }` with `$pull`. Under concurrent session-setup races on the same `preKeyId`, at most one sender succeeds (`204`) and concurrent losers receive `409 Conflict` (`prekey_already_consumed`).

---

## Responses

- `204 No Content`: Prekey atomically consumed and removed.
- `404 Not Found` (`key_bundle_not_found`): Target `(userId, deviceId)` bundle does not exist.
- `409 Conflict` (`prekey_already_consumed`): Prekey was already consumed by another sender.
- `401 Unauthorized` (`invalid_token`): Missing or invalid JWT.
