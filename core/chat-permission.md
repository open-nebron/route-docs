# Check Chat Permission (`GET /users/:userId/chat-permission`)

Internal service-to-service endpoint used by `chat-service` to verify whether `requesterId` is allowed to initiate a new 1:1 DM with `:userId` under `DECISION_DM_RULE`.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/users/:userId/chat-permission`
- **Authentication**: Internal service token (`x-internal-token: <INTERNAL_TOKEN>`) — user JWTs are rejected (`403`)
- **Cache**: Redis `chat-perm:{requesterId}:{userId}` (TTL `300s`), invalidated on `core.user.privacy_changed`, `follow`, and `unfollow`
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `x-internal-token` | `<INTERNAL_TOKEN>` | Yes | Shared internal service secret |

### Path & Query Parameters
| Parameter | Location | Type | Required | Description |
|---|---|---|---|---|
| `userId` | Path | `string` | Yes | Target user ID |
| `requesterId` | Query | `string` | Yes | Caller user ID initiating the DM |

---

## Decision Logic

1. Target is public (`isPrivate: false`) -> `{ allowed: true, reason: null }`
2. `userId === requesterId` -> `{ allowed: true, reason: null }`
3. Target follows `requesterId` (`follows` row `userId -> requesterId` exists) -> `{ allowed: true, reason: null }`
4. Otherwise -> `{ allowed: false, reason: "private_account_no_mutual_follow" }`

*(Existing conversations are checked locally by `chat-service` in ScyllaDB before calling this endpoint.)*

---

## Response (`200 OK`)

```json
{
  "allowed": false,
  "reason": "private_account_no_mutual_follow"
}
```

---

## Error Responses

| Status | Code | Description |
|---|---|---|
| `400` | `validation_error` | Missing `requesterId` query parameter |
| `403` | `forbidden` | Missing or invalid `x-internal-token` |
| `404` | `user_not_found` | Target user does not exist |

---

## Curl Example

```bash
curl -s "http://localhost:4002/users/11111111-1111-4111-8111-111111111111/chat-permission?requesterId=22222222-2222-4222-8222-222222222222" \
  -H "x-internal-token: dev-internal-token"
```
