# Fetch User Public Key Bundles (`GET /keys/:userId`)

Retrieves all registered device Signal / PQXDH public key bundles for a target user so senders can establish pairwise encrypted sessions.

---

## Route Overview

- **Method / Path**: `GET /keys/:userId` (`core-api:4002`, Web Proxy `/api/core/keys/:userId`)
- **Authentication**: Bearer JWT required
- **Rate Limit**: `60` requests / minute per user (`ratelimit:keys_get`)

---

## Path Parameters

- **`userId`**: Target user's Nebron `userId`.

---

## Response (`200 OK`)

Returns all devices registered for the user. Each device includes up to `10` available `oneTimePreKeys` from its pool.

```json
{
  "devices": [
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
  ]
}
```

- Returns `{ "devices": [] }` if the user has not published E2E keys yet.
- `401 Unauthorized` (`invalid_token`): Missing or invalid JWT.
- `429 Too Many Requests` (`rate_limit_exceeded`): Rate limit exceeded (`60/min`).
