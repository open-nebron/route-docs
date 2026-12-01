# Withdraw Follow Request (`DELETE /users/me/follow-requests/:id`)

Allows the requester to withdraw their own pending outgoing follow request silently.

---

## Route Overview

- **Method**: `DELETE`
- **Path**: `/users/me/follow-requests/:id`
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
Request deleted; emits `core.follow_request.withdrawn`.

---

## Error Responses

| Status | Code | Description |
|---|---|---|
| `403` | `not_request_owner` | Authenticated user is not the requester |
| `404` | `request_not_found` | Request does not exist or is not pending |

---

## Curl Example

```bash
curl -i -X DELETE http://localhost:4002/users/me/follow-requests/6b0e5adad102855c3a3738ae \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```
