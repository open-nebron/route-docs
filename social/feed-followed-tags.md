# Followed Hashtags Feed (`GET /feed/followed-hashtags`)

Returns posts containing hashtags followed by the authenticated user sorted by `createdAt` descending, excluding own posts, blocked users, deleted posts, and banned hashtags.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/feed/followed-hashtags`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 100 requests per minute per user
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
| `limit` | `integer` | No | `1`–`50` (default `20`) | Page size |
| `before` | `string` | No | ISO 8601 `date-time` | Pagination cursor |

---

## Response

### 200 OK
Paginated posts enriched with author (`verified` included) and engagement metrics.

```json
{
  "data": [
    {
      "id": "674c1a009a1b2c3d4e5f6780",
      "body": "Golden hour #photography",
      "hashtags": ["photography"],
      "likeCount": 42,
      "commentCount": 5,
      "author": {
        "userId": "6b0ba73a722686b4a2cff69f",
        "username": "alex.smith",
        "name": "Alex Smith",
        "avatarUrl": null,
        "verified": true
      },
      "createdAt": "2026-11-30T12:00:00.000Z"
    }
  ],
  "hasMore": false
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | `limit` or `before` query parameter is invalid |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `429` | `rate_limit_exceeded` | Exceeded 100 requests per minute |

---

## Curl Example

```bash
curl -i "http://localhost:4002/feed/followed-hashtags?limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"data":[{"id":"674c1a009a1b2c3d4e5f6780","hashtags":["photography"]}],"hasMore":false}
```

---

## Related Endpoints

- [Get Personalized Feed](./feed-get.md)
- [List Followed Hashtags](./hashtag-followed-list.md)
