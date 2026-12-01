# Get User Public Stats (`GET /users/:userId/stats`)

Returns aggregate public statistics for a user while respecting privacy settings (`showOnlineStatus`, `showLastSeen`) and block relationships.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/users/:userId/stats`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 60 requests per minute per user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `userId` | `string` | Yes | Target user ID |

### Body Parameters
None.

---

## Response

### 200 OK
Public aggregate user statistics (and private fields if `userId` matches caller).

```json
{
  "userId": "6b0ba73a722686b4a2cff6a0",
  "postCount": 24,
  "reelCount": 6,
  "totalLikesReceived": 412,
  "totalViewsReceived": 3890,
  "followerCount": 145,
  "followingCount": 88,
  "online": true,
  "lastSeenAt": "2026-11-30T14:25:00.000Z"
}
```

> **Note:** User profile and author objects across `/users/:userId`, `/users/by-username/:username`, `/users/search`, `/feed`, `/posts/*`, `/comments/*`, `/reels/*`, and `/stories` always include `verified: boolean`.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Target user profile does not exist |
| `429` | `rate_limit_exceeded` | Exceeded 60 requests per minute |

---

## Curl Example

```bash
curl -i http://localhost:4002/users/6b0ba73a722686b4a2cff6a0/stats \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"userId":"6b0ba73a722686b4a2cff6a0","postCount":24,"reelCount":6,"followerCount":145,"followingCount":88}
```

---

## Related Endpoints

- [Get My Stats](./user-stats-me.md)
- [Follow User](./follow-user.md)

---

## Privacy Visibility

- Returns `403 private_account` (with header `X-Private-Account: 1`) if the target account is private and the viewer is not a follower (or self/admin). See [privacy-model.md](./privacy-model.md).
