# List Followed Hashtags (`GET /users/me/followed-hashtags`)

Returns the authenticated user's followed hashtags sorted by `followedAt` descending, including `followerCount` and `banned` flag.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/users/me/followed-hashtags`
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
| `limit` | `integer` | No | `1`–`100` (default `50`) | Page size |
| `before` | `string` | No | ISO 8601 `date-time` | Cursor timestamp for older follows |

---

## Response

### 200 OK
Paginated list of followed hashtags.

```json
{
  "data": [
    {
      "tag": "photography",
      "followerCount": 32,
      "followedAt": "2026-11-30T15:30:00.000Z",
      "banned": false
    }
  ],
  "hasMore": false
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | `limit` outside `1`–`100` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |

---

## Curl Example

```bash
curl -i "http://localhost:4002/users/me/followed-hashtags?limit=50" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"data":[{"tag":"photography","followerCount":32,"banned":false}],"hasMore":false}
```

---

## Related Endpoints

- [Follow Hashtag](./hashtag-follow.md)
- [Followed Hashtags Feed](./feed-followed-tags.md)
