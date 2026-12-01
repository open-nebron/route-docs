# Approve Follow Request (`POST /users/me/follow-requests/:id/approve`)

Approves a pending incoming follow request, creates the follow relationship, updates follower/following counts, deletes the request row, emits `core.follow_request.approved` + `core.user.followed`, and notifies the requester via WebSocket (`follow_request.approved`).

---

## Route Overview

- **Method**: `POST`
- **Path**: `/users/me/follow-requests/:id/approve`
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
Request approved and follow created.

---

## Error Responses

| Status | Code | Description |
|---|---|---|
| `403` | `not_request_target` | Authenticated user is not the target of the request |
| `403` | `blocked` | A block exists between requester and target |
| `404` | `request_not_found` | Request does not exist or is not pending |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/users/me/follow-requests/6b0e5adad102855c3a3738ae/approve \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```
