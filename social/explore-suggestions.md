# Explore Creator Suggestions (`GET /explore/suggestions`)

Returns personalized creator follow suggestions combining friend-of-friend graphs, similar interests, and popular creators, excluding already-followed, blocked, and banned users.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/explore/suggestions`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `limit` | `integer` | No | `1`–`50` (default `10`) | Maximum number of suggested creators |

---

## Response

### 200 OK
Array of suggested user profiles with recommendation reasons.

```json
[
  {
    "userId": "6b0ba73a722686b4a2cff6a1",
    "username": "maya.chen",
    "name": "Maya Chen",
    "bio": "Street & architectural photography",
    "avatarUrl": "https://media.nebron.com/users/6b0ba73a722686b4a2cff6a1/avatar/photo.jpg",
    "followerCount": 820,
    "reason": "mutual_followers",
    "mutualCount": 3
  }
]
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | `limit` is outside `1`–`50` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |

---

## Curl Example

```bash
curl -i "http://localhost:4002/explore/suggestions?limit=10" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
[{"userId":"6b0ba73a722686b4a2cff6a1","username":"maya.chen","reason":"mutual_followers"}]
```

---

## Related Endpoints

- [Follow User](./follow-user.md)
- [Explore Trending Content](./explore-trending.md)
