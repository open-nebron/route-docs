# Get Personalized Feed (`GET /feed`)

Returns posts from users followed by the authenticated user sorted by `createdAt` descending. When `includeFollowedTags=true`, blends in posts from non-banned hashtags followed by the user, deduplicated and paginated by `before` cursor.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/feed`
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
| `before` | `string` | No | ISO 8601 `date-time` | Cursor timestamp for older posts |
| `includeFollowedTags` | `boolean` | No | Default `false` | Blend posts from followed non-banned hashtags |

---

## Response

### 200 OK
Paginated feed posts enriched with `author` (including `verified`) and engagement counts.

```json
{
  "data": [
    {
      "id": "674c1a009a1b2c3d4e5f6780",
      "body": "Golden hour #photography",
      "imageUrl": "https://media.nebron.com/posts/sample.jpg",
      "blurhash": "L6PZfSi_.AyE_3t7t7R**0o#DgR4",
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
| `400` | `validation_error` | Invalid `limit` or `before` cursor |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `429` | `rate_limit_exceeded` | Exceeded 100 requests per minute |

---

## Curl Example

```bash
curl -i "http://localhost:4002/feed?limit=20&includeFollowedTags=true" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"data":[{"id":"674c1a009a1b2c3d4e5f6780","author":{"username":"alex.smith","verified":true}}],"hasMore":false}
```

---

## Related Endpoints

- [Followed Hashtags Feed](./feed-followed-tags.md)
- [Follow Hashtag](./hashtag-follow.md)
