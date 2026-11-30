# Get My Stats (`GET /users/me/stats`)

Returns full aggregate public and private statistics for the authenticated user, including total bookmarks (`savedCount`), shares/saves received, and current privacy preferences.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/users/me/stats`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 60 requests per minute per user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Body Parameters
None.

---

## Response

### 200 OK
Aggregate public and private statistics for the caller.

```json
{
  "userId": "6b0ba73a722686b4a2cff69f",
  "postCount": 12,
  "reelCount": 4,
  "totalLikesReceived": 198,
  "totalViewsReceived": 1420,
  "followerCount": 52,
  "followingCount": 34,
  "online": true,
  "lastSeenAt": "2026-11-30T14:28:00.000Z",
  "savedCount": 19,
  "totalSharesReceived": 21,
  "totalSavesReceived": 37,
  "privacy": {
    "showOnlineStatus": "everyone",
    "showLastSeen": "everyone"
  }
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Caller profile does not exist |
| `429` | `rate_limit_exceeded` | Exceeded 60 requests per minute |

---

## Curl Example

```bash
curl -i http://localhost:4002/users/me/stats \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"userId":"6b0ba73a722686b4a2cff69f","postCount":12,"savedCount":19,"totalSharesReceived":21,"totalSavesReceived":37}
```

---

## Related Endpoints

- [Get User Public Stats](./user-stats-public.md)
- [Get Creator Analytics Overview](../analytics/analytics-overview.md)
