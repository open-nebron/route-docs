# Explore Trending Content (`GET /explore/trending`)

Returns trending posts or reels ranked by engagement velocity over the selected period, excluding blocked and banned authors.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/explore/trending`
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
| `type` | `string` | No | `"posts" \| "reels"` (default `"posts"`) | Content type to rank |
| `period` | `string` | No | `"24h" \| "7d" \| "30d"` (default `"7d"`) | Lookback window |
| `limit` | `integer` | No | `1`–`50` (default `20`) | Maximum number of trending items |

---

## Response

### 200 OK
Ranked trending posts or reels.

```json
{
  "type": "posts",
  "period": "7d",
  "items": [
    {
      "id": "674c1a009a1b2c3d4e5f6780",
      "authorId": "6b0ba73a722686b4a2cff69f",
      "body": "Exploring distributed caches #systems",
      "likeCount": 87,
      "commentCount": 19,
      "shareCount": 12,
      "createdAt": "2026-11-29T10:00:00.000Z"
    }
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `type`, `period`, or `limit` outside `1`–`50` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |

---

## Curl Example

```bash
curl -i "http://localhost:4002/explore/trending?type=posts&period=7d&limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"type":"posts","period":"7d","items":[{"id":"674c1a009a1b2c3d4e5f6780","likeCount":87}]}
```

---

## Related Endpoints

- [Explore Creator Suggestions](./explore-suggestions.md)
- [Search Social Content](./search-social.md)
- [Get Trending Hashtags](./hashtag-trending.md)

---

## Privacy Visibility

- Excludes all posts and reels authored by private accounts (`isPrivate: true`). See [privacy-model.md](./privacy-model.md).
