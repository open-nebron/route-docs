# Get Follow Status (`GET /users/:userId/follow-status`)

Lightweight endpoint returning the follow and pending-request relationship between the authenticated viewer and a target user.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/users/:userId/follow-status`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 60 requests per minute per authenticated user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `userId` | `string` | Yes | Target user ID |

---

## Response (`200 OK`)

```json
{
  "isFollowing": false,
  "isPrivate": true,
  "hasPendingRequest": true,
  "pendingRequestId": "6b0e5adad102855c3a3738ae",
  "isFollowedByThem": false
}
```

---

## Error Responses

| Status | Code | Description |
|---|---|---|
| `401` | `invalid_token` | Missing or invalid JWT |
| `404` | `user_not_found` | Target user does not exist |
| `429` | `rate_limit_exceeded` | Exceeded 60 req/min |

---

## Curl Example

```bash
curl -s http://localhost:4002/users/6b0ba73a722686b4a2cff6a0/follow-status \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```
