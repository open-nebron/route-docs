# Cancel Follow Request (`POST /users/me/follow-requests/:id/cancel`)

Silently denies/cancels a pending incoming follow request (Model B: no rejection notification, no cooldown; requester's button returns to `Follow`).

---

## Route Overview

- **Method**: `POST`
- **Path**: `/users/me/follow-requests/:id/cancel`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Follow request ID |

---

## Response

### 204 No Content
Request deleted; emits `core.follow_request.cancelled` without notifying the requester.

---

## Error Responses

| Status | Code | Description |
|---|---|---|
| `403` | `not_request_target` | Authenticated user is not the target of the request |
| `404` | `request_not_found` | Request does not exist or is not pending |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/users/me/follow-requests/6b0e5adad102855c3a3738ae/cancel \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```
