# Resolve Usernames (`POST /users/resolve-usernames`)

Internal service-to-service batch endpoint for resolving `@username` tokens to `userId`s (case-insensitive).

---

## Route Overview

- **Method**: `POST`
- **Path**: `/users/resolve-usernames`
- **Authentication**: Internal service token (`x-internal-token: <INTERNAL_TOKEN>`) — user JWTs are rejected (`403`)
- **Rate Limit**: 300 requests per minute per `INTERNAL_TOKEN` caller
- **Service**: `core-backend` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `x-internal-token` | `<INTERNAL_TOKEN>` | Yes | Shared internal service secret |
| `Content-Type` | `application/json` | Yes | JSON payload |

### Body Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `usernames` | `string[]` | Yes | 1–50 items | Usernames to resolve (normalized to lowercase) |

### Example Request Body
```json
{
  "usernames": ["Alice", "bob_dev", "unknown_user"]
}
```

---

## Response (`200 OK`)

Returns a map of lowercase username to `userId` (or `null` if not found):

```json
{
  "alice": "11111111-1111-4111-8111-111111111111",
  "bob_dev": "22222222-2222-4222-8222-222222222222",
  "unknown_user": null
}
```

---

## Error Responses

| Status | Code | Description |
|---|---|---|
| `400` | `invalid_payload` | `usernames` missing, empty, or exceeds 50 items |
| `403` | `forbidden` | Missing or invalid `x-internal-token` |
| `429` | `rate_limit_exceeded` | Exceeded 300 req/min per internal caller |

---

## Curl Example

```bash
curl -s -X POST http://localhost:4002/users/resolve-usernames \
  -H "x-internal-token: dev-internal-token" \
  -H "Content-Type: application/json" \
  -d '{"usernames":["alice","nobody"]}'
```
